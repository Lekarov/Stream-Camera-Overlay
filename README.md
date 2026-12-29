<div align="center">

# 🎥 Maintainer Overlay Cam

**Overlay caméra pour stream (Twitch / OBS / StreamElements), en 2 formats prêts à l'emploi.**

[![Format](https://img.shields.io/badge/format-16%3A9%20%7C%201%3A1-blueviolet)](#-formats-disponibles)
[![License](https://img.shields.io/badge/license-libre%20d%27utilisation-green.svg)](#-acc%C3%A8s--licence)
[![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-blue)](#)
[![Status](https://img.shields.io/badge/status-active-brightgreen)](#)
[![Plateforme](https://img.shields.io/badge/plateforme-StreamElements-6441A4?logo=streamelements&logoColor=white)](https://streamelements.com/)

</div>

---

## 🔥 Présentation

**Maintainer Overlay Cam** habille ta caméra de stream avec un cadre animé, des effets
visuels réactifs et un système de stats + réseaux sociaux intégré. Deux thèmes au
choix : ⚔️ **Diablo** (dark fantasy) et ⚡ **Cyber** (néon futuriste).

Ce dépôt regroupe les **deux formats** de l'overlay — avant en deux projets séparés,
désormais réunis ici pour n'avoir qu'un seul endroit à suivre.

## 📐 Formats disponibles

| Format | Résolution | Idéal pour | Accès rapide |
|---|---|---|---|
| 🖥️ **16:9** | 640×360 | Scène principale, webcam classique | [📂 Dossier `16-9/`](16-9) |
| ⬛ **1:1 (carré)** | 480×480 | TikTok Live, scènes compactes, multiscène OBS | [📂 Dossier `1-1/`](1-1) |

### 🔗 Liens rapides d'import (StreamElements)

Copie-colle directement depuis GitHub dans les onglets du widget custom :

**16:9**
- [`CAM_HTML.html`](16-9/CAM_HTML.html) · [`CAM_CSS.css`](16-9/CAM_CSS.css) · [`CAM_JS.js`](16-9/CAM_JS.js) · [`CAM_FIELDS.json`](16-9/CAM_FIELDS.json)

**1:1**
- [`CAM_HTML.html`](1-1/CAM_HTML.html) · [`CAM_CSS.css`](1-1/CAM_CSS.css) · [`CAM_JS.js`](1-1/CAM_JS.js) · [`CAM_FIELDS.json`](1-1/CAM_FIELDS.json)

> 💡 Sur GitHub, ouvre le fichier puis clique sur **Raw** pour copier le contenu brut.

---

## 🖼️ Aperçus

<p align="center"><b>Format 16:9</b></p>
<p align="center">
  
  
</p>
<p align="center">
  
  
</p>

<p align="center"><b>Format 1:1 (carré)</b></p>
<p align="center">
  
  
</p>

---

## 🆓 Accès & licence

- ✅ 100% gratuit
- ✅ Libre d'utilisation
- ✅ Aucune attribution obligatoire
- ✅ Modifiable facilement

## 🧠 Système intégré

- 🎥 **Cadre caméra** — bordure animée, coins dynamiques, effets (glow, glitch, scanlines)
- 📊 **Bandeau intelligent** — rotation automatique : dernier follow, dernier sub, bits,
  donations, raid, durée du stream (données live ou fallback automatique)
- 📱 **Réseaux sociaux** — jusqu'à 6 plateformes, rotation et logos dynamiques
- 🎯 **Objectifs dynamiques** — followers / abonnements, switch automatique
- ✨ **Effets événements** — flash écran, vague lumineuse, texte animé, éclairs, particules

## ⚙️ Structure de chaque dossier

Les deux formats partagent la même base technique, chacun dans son dossier :

```
16-9/  ou  1-1/
├── CAM_HTML.html     # Structure de l'overlay
├── CAM_CSS.css        # Design + animations
├── CAM_JS.js          # Logique dynamique
└── CAM_FIELDS.json    # Configuration complète (StreamElements Fields)
```

Tout se configure ensuite dans **`CAM_FIELDS.json`** : thème (Diablo/Cyber), intensité
des effets, stats, réseaux, objectifs.

## 🚀 Installation (StreamElements + OBS)

1. **StreamElements** → connecte-toi, va dans **Overlays**
2. **New Overlay** → choisis la résolution correspondant au format voulu
3. **Add Widget** → **Custom Widget**
4. Importe les 4 fichiers du dossier choisi (`16-9/` ou `1-1/`) dans les onglets
   **HTML**, **CSS**, **JS**, **Fields**
5. **Done** puis sauvegarde l'overlay
6. Dans **OBS**, ajoute une **source navigateur** et colle l'URL de l'overlay

## 🩺 Notes

- Les deux formats sont des variantes indépendantes optimisées chacune pour sa
  résolution (disposition du bandeau, tailles, effets) : modifie le dossier
  correspondant à ton usage, pas besoin de synchroniser les deux.
- Historique : ce dépôt remplace les anciens dépôts séparés
  `Maintainer-Overlay-Cam-16x9-V1` et `Maintainer-Overlay-Cam-1x1-V1`, désormais
  réunis ici.

---

<div align="center">

Fait avec ❤️ pour la communauté stream.

</div>
