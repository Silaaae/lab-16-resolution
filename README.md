# LAB 16 : Inspection HTTPS Android : Désactivation du SSL Pinning avec Objection + Proxy (Burp/mitmproxy)

**Auteur : Nisrine Gorfti**
**Institution : EMSI - École Marocaine des Sciences de l'Ingénieur**

**Objectif :** Utiliser Objection (surcouche Frida) pour désactiver le SSL Pinning d'une application Android, intercepter son trafic HTTPS en clair via un proxy (Burp Suite / mitmproxy), et valider la capture des requêtes.

---

## Prérequis

| Composant | Détail |
|---|---|
| OS | Windows (PowerShell), macOS ou Linux |
| Python | 3.8+ avec pip |
| ADB | Android Platform Tools |
| Frida | PC + frida-server Android — versions identiques |
| Appareil Android | Android 8+ avec Débogage USB activé |
| Proxy | Burp Suite ou mitmproxy sur le PC |

---

## Vérifications rapides

Avant de démarrer, vérification que les outils de base sont bien installés et accessibles :

```bash
python --version
pip --version
adb version
```

![Vérifications des versions](https://github.com/user-attachments/assets/f4a5f58f-b920-4be4-82d4-2f463ec9212a)

Python, pip et ADB — tout est en ordre.

---

## Étape 1 — Installer Objection et Frida côté PC

**Option recommandée (environnement isolé avec pipx)**
```bash
pip install --user pipx
pipx ensurepath
pipx install objection
```

**Option via pip classique**
```bash
pip install --upgrade objection frida frida-tools
```

**Vérification**
```bash
objection --version
frida --version
python -c "import frida; print(frida.__version__)"
```

![Installation Objection et Frida](https://github.com/user-attachments/assets/e9a79504-4b69-4390-a0de-23c16dff7813)

Installation réussie — Objection et Frida opérationnels.

> **Note Windows :** si `objection` n'est pas reconnu, ajoutez le dossier `Scripts` de Python au PATH : `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts`

---

## Étape 2 — Préparer l'appareil et démarrer frida-server

**2.1 — Activer le Débogage USB et vérifier la connexion**
```bash
adb devices
```

**2.2 — Identifier l'architecture CPU**
```bash
adb shell getprop ro.product.cpu.abi
# Exemple : x86, x86_64, arm64-v8a, armeabi-v7a
```

**2.3 — Pousser et démarrer frida-server sur l'appareil**
```bash
adb push frida-server-android-x86 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

![Frida-server démarré](https://github.com/user-attachments/assets/6e0485f3-7f1e-4d6d-8a90-7fe934cbb171)

Fichier poussé, permissions définies, serveur démarré en écoute.

**2.4 — Vérifier la visibilité de l'appareil par Frida**
```bash
frida-ps -Uai
```

![Appareil détecté par Frida](https://github.com/user-attachments/assets/8a51452d-a2c3-467a-b41d-657302dc5f59)

L'appareil est détecté et les applications en cours d'exécution sont listées.

> ⚠️ **Versions alignées :** `frida --version` (PC) doit correspondre exactement à la version du `frida-server` téléchargé.

---

## Étape 3 — Configurer le proxy et installer la CA

**3.1 — Configurer le proxy Wi-Fi sur l'appareil Android**

Sur le téléphone : Paramètres Wi-Fi → Modifier le réseau :
- Proxy : Manuel
- Hostname : adresse IP du PC
- Port : 8080

![Configuration proxy Wi-Fi Android](https://github.com/user-attachments/assets/162d52cc-ce45-4f24-a1a3-3af7bc2c673e)

**3.2 — Installer le certificat CA du proxy**

- **Burp Suite** : visitez `http://burp` depuis le navigateur du téléphone → téléchargez et installez le certificat
- **mitmproxy** : visitez `http://mitm.it` → choisissez Android → installez

---

## Étape 4 — Lancer l'app avec Objection et désactiver le pinning

**4.1 — Identifier le package de l'application cible**
```bash
frida-ps -Uai
```

**4.2 — Stratégie 1 : Injection au démarrage (spawn) — Recommandée**

Utilisée quand l'app effectue le pinning très tôt au démarrage :
```bash
objection -g com.target.app explore --startup-command "android sslpinning disable"
```

**4.3 — Stratégie 2 : Attache à une app déjà ouverte (attach)**
```bash
# Ouvrez l'app normalement sur le téléphone, puis :
objection -g com.target.app explore

# Une fois dans la console Objection :
android sslpinning disable
```

![SSL Pinning désactivé](https://github.com/user-attachments/assets/83a83968-bfa3-4a18-aa0d-7a878bc1df2f)

Les hooks sont installés — Custom TrustManager ready, `TrustManagerImpl.verifyChain()` et `checkTrustedRecursive()` sont surchargés. Le job `android-sslpinning-disable` est enregistré.

---

## Étape 5 — Validation

Après désactivation du SSL Pinning, toutes les requêtes HTTPS de l'application transitent en clair via le proxy. Vérifications effectuées :

- ✅ Trafic HTTPS visible dans Burp Suite
- ✅ Requêtes interceptées sans erreur de certificat
- ✅ Données applicatives lisibles en clair

---

## Constats de Sécurité

| ID | Vulnérabilité | Sévérité | Impact |
|---|---|---|---|
| V1 | SSL Pinning contournable via Frida | 🔴 Élevée | Interception du trafic HTTPS |
| V2 | App rétro-ingénierable (pas d'obfuscation) | 🟡 Moyenne | Analyse du code source facilitée |
| V3 | Certificats utilisateur acceptés | 🟡 Moyenne | Proxy MITM possible |

## Remédiations Proposées

1. **Renforcer le SSL Pinning** — Implémenter le pinning au niveau natif (NDK) pour résister à Frida
2. **Détection de Frida** — Intégrer des mécanismes anti-tampering et de détection d'environnement instrumenté
3. **Obfuscation du code** — Utiliser R8/ProGuard pour compliquer la rétro-ingénierie
4. **Network Security Config** — Restreindre les CA acceptées aux CA système uniquement

---

*Nisrine Gorfti — EMSI — 2026-06-01*
*Analyse réalisée dans le cadre du cours de sécurité mobile — usage pédagogique uniquement*
