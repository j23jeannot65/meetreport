# 📱 MeetReport — Installation sur téléphone

## Qu'est-ce que MeetReport ?

MeetReport est une **Progressive Web App (PWA)** qui transforme vos enregistrements audio de réunion en rapports structurés intelligents, propulsée par Claude AI (Anthropic).

---

## 🚀 Installation sur votre téléphone

### Sur iPhone / iPad (Safari)
1. Ouvrez le fichier `index.html` via un serveur local **ou** hébergez les fichiers en ligne
2. Appuyez sur le bouton **Partager** (icône carrée avec flèche) en bas de Safari
3. Faites défiler et appuyez sur **"Sur l'écran d'accueil"**
4. Nommez l'app "MeetReport" et confirmez

### Sur Android (Chrome)
1. Ouvrez l'app dans Chrome
2. Une bannière d'installation apparaît automatiquement → appuyez **"Installer"**
3. Ou : menu ⋮ → **"Ajouter à l'écran d'accueil"**

---

## ⚙️ Configuration requise

### Option A — Hébergement local (recommandé pour tester)
```bash
# Python
python3 -m http.server 8080 --directory /chemin/vers/meetreport

# Node.js
npx serve /chemin/vers/meetreport
```
Puis ouvrez `http://localhost:8080` sur votre téléphone (même réseau WiFi).

### Option B — Hébergement en ligne gratuit
Déposez les fichiers sur :
- [Netlify Drop](https://app.netlify.com/drop) (glisser-déposer le dossier)
- [Vercel](https://vercel.com)
- [GitHub Pages](https://pages.github.com)

---

## 🔑 Clé API Anthropic

1. Créez un compte sur [console.anthropic.com](https://console.anthropic.com)
2. Générez une clé API (onglet **API Keys**)
3. Dans MeetReport → **Réglages** → collez votre clé
4. La clé est stockée **uniquement** sur votre appareil

---

## 📁 Fichiers inclus

| Fichier | Description |
|---------|-------------|
| `index.html` | Application principale |
| `manifest.json` | Configuration PWA |
| `sw.js` | Service Worker (offline) |
| `icon-192.png` | Icône app 192×192 |
| `icon-512.png` | Icône app 512×512 |

---

## 🎯 Fonctionnalités

- 🎙️ **Transcription** automatique de l'audio (M4A, MP3, WAV, OGG…)
- 📋 **4 types de rapports** : Complet, Exécutif, Actions, Technique
- 🌍 **Multilingue** : FR, EN, ES, DE, IT, PT, AR
- 💾 **Historique** : 50 derniers rapports sauvegardés
- 📤 **Export** : Copier ou partager le rapport
- 📲 **Installable** sur iOS et Android
- 🔒 **Privé** : données sur votre appareil uniquement

---

## ⚠️ Notes importantes

- L'app nécessite une **connexion internet** pour appeler l'API Claude
- Les fichiers audio volumineux (>25 Mo) peuvent prendre 1-2 minutes
- Coût estimé : ~$0.01-0.05 par réunion selon la durée
