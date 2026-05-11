# 🏫 Renov'Act — PSC N°65

> **Rénover pour éduquer — Éduquer pour construire**

---

## 📌 À propos du projet

**Renov'Act** est un projet socioculturel (PSC N°65) porté par un groupe d'étudiants organisateurs bénévoles, unis par la volonté de mettre leurs compétences au service de l'intérêt général.

L'initiative a consisté en la **réhabilitation complète de la salle de classe préparatoire** de l'École Primaire El Nagr, située à **El Nagr, Kalaa Sghira (Sousse)**, afin de la transformer en un espace d'apprentissage moderne, flexible et durable.

Notre objectif : offrir aux élèves un environnement sain et stimulant, propice à la concentration et à l'éveil de leur créativité.

---

## 🎯 Objectifs

- Réhabiliter un espace scolaire vétuste en lieu de vie moderne
- Offrir aux élèves un cadre d'apprentissage ergonomique et inspirant
- Fédérer la communauté locale autour d'un projet solidaire
- Démontrer l'impact d'une équipe soudée sur le bien commun

---

## 🚀 Phases du projet

### 1. 🔍 Recherche & Partenariats
Mobilisation de l'équipe pour démarcher des sponsors et obtenir un mécénat en matériaux. Communication active sur les réseaux sociaux pour fédérer la communauté locale.

### 2. 🏗️ Phase Chantier
Travail collectif intensif sur le terrain :
- Peinture des murs
- Pose d'un revêtement de sol
- Installation d'un mobilier ergonomique

### 3. 🎉 Inauguration
Célébration festive à l'issue des onze semaines d'efforts — une journée mémorable dédiée aux enfants, à leurs familles et à l'équipe pédagogique.

---

## 📊 Chiffres clés

| Indicateur | Valeur |
|---|---|
| ⏱️ Durée du projet | 11 semaines |
| 🏫 Salles rénovées | 1 |
| 💪 Bénévolat | 100% |
| 📍 Lieu | Ecole Primaire El Nagr Kala Sghira, Sousse |
| 🌱 Impact | Durable & intergénérationnel |

---

## 🌍 Impact

> *"L'enthousiasme des élèves découvrant leur nouvel espace moderne a constitué notre plus belle récompense."*

Au-delà de l'aspect esthétique, la salle est devenue un **lieu de vie ergonomique et sain**, confirmant l'impact durable de cette action sur les générations d'élèves à venir.

---

## 📸 Galerie

Retrouvez les photos avant/après et l'album du chantier sur la [landing page du projet](https://votre-lien-ici).

---

## 📬 Réseaux sociaux

[![Instagram](https://www.instagram.com/renov_act_psc/)

---
---

# 🛠️ Documentation Technique

> Landing page statique **mono-fichier** — HTML / CSS / JavaScript vanilla, zéro framework, zéro dépendance locale.

---

## 📁 Structure du projet

```
renovact/
│
├── README.md                       ← Ce fichier
├── Landing_page_renovact_v7.html   ← Page principale (tout-en-un)
├── logo_renovact.png               ← Logo du projet
│
├── Image_chantiller_psc/           ← Photos du chantier (70 images .webp)
│   ├── avant1.webp                 ← Photo "Avant" slider 1
│   ├── avant2.webp                 ← Photo "Avant" slider 2
│   └── 1.webp → 74.webp
│
└── Image_journee/                  ← Photos de l'inauguration (10 images .webp)
    └── 1.webp → 7.webp
```

---

## 🔗 Dépendances externes (CDN)

| Ressource | Usage |
|---|---|
| Google Fonts — Bebas Neue & Nunito | Typographie |
| Font Awesome 6.5 | Icônes |
| YouTube embed | Vidéo lazy-loaded |

Toutes les dépendances sont chargées via CDN — **aucun `npm install` requis**.

---

## 🧩 Composants & Fonctionnalités

### 🌀 Loader de page
Écran de chargement animé (logo pulse + barre de progression orange → jaune). La progression est simulée par intervalle de ~140ms, puis le loader disparaît en fondu et est supprimé du DOM au `window load`.

---

### 🖼️ Slider Avant / Après
Comparateur d'images interactif avec handle draggable, supportant souris et tactile.

```javascript
function mkBA(wId, bwId, blId, bhId)
// wId  → conteneur principal
// bwId → wrapper image "Avant" (clip via width%)
// blId → ligne séparatrice
// bhId → handle de glissement
```

Deux instances : salle vue 1 (`sl1`) et salle vue 2 (`sl2`).

---

### 🎠 Carousel photo
Galerie swipeable avec navigation par flèches, dots et lazy loading des images.

```javascript
initCarousel(id, total)    // Initialise un carousel
slide(id, dir)             // Navigue de ±1
goTo(id, i)                // Saute à l'index i
lazyLoadSlides(id, idx)    // Charge les slides idx-1 → idx+2 uniquement
```

| Carousel | ID | Slides |
|---|---|---|
| Album Chantier | `chantier` | 70 photos |
| Album Inauguration | `inaug` | 10 photos |

Les images utilisent `data-src` au lieu de `src` — chargées uniquement quand la slide est proche. Transition `opacity 0 → 1` au chargement. Sur mobile, swipe détecté par delta X > 40px.

---

### 🔍 Lightbox
Visionneuse plein écran au clic sur une slide, avec navigation clavier.

```javascript
openLb(album, idx)   // Ouvre sur l'image idx
lbNav(dir)           // Navigation ±1 + préchargement suivant
closeLb()            // Ferme et vide le src
```

Raccourcis : `Escape` pour fermer · `←` `→` pour naviguer · clic sur l'overlay pour fermer.

---

### 🎥 Vidéo YouTube (Lazy Embed)
L'iframe YouTube n'est injectée qu'au clic sur la miniature, évitant tout chargement inutile au démarrage.

```javascript
function loadVid() {
  // Fade out miniature → inject src avec ?autoplay=1
}
```

**ID YouTube :** `fabbqi1FBYM`

---

### 👁️ Scroll Reveal
Apparition animée des sections au scroll via `IntersectionObserver` (seuil 8%).

```css
.reveal         { opacity: 0; transform: translateY(28px); transition: 0.6s }
.reveal.visible { opacity: 1; transform: translateY(0) }
```

---

## 🎨 Design System

```css
:root {
  --orange:  #FF7800;                /* Couleur principale */
  --orange2: #FF9F43;                /* Dégradé orange clair */
  --green:   #2E9E3C;                /* Accents verts */
  --yellow:  #FFD93D;                /* Accents jaunes */
  --dark:    #0E1012;                /* Fond principal */
  --card:    #181B1F;                /* Fond des cartes */
  --card2:   #1F2328;                /* Fond des slides */
  --text:    #F0F0F0;                /* Texte principal */
  --muted:   #888;                   /* Texte secondaire */
  --border:  rgba(255,255,255,0.07); /* Bordures subtiles */
  --radius:  20px;                   /* Border-radius global */
}
```

**Polices :** `Bebas Neue` (titres, stats) · `Nunito` 400–900 (corps de texte)

---

## 📐 Layout & Responsive

- **Max-width contenu :** `720px` centré
- **Mobile-first**, conçu pour mobile, s'adapte au desktop
- **`100svh`** pour le hero (safe viewport height iOS)
- **`clamp(3.8rem, 20vw, 6rem)`** pour la typographie fluide du titre
- **`aspect-ratio: 16/10`** sur carousels et sliders
- **Format images :** `.webp` exclusivement

---

## ⚡ Performances

| Technique | Détail |
|---|---|
| Lazy loading images | `data-src` → `src` uniquement au besoin |
| `loading="lazy"` | Attribut natif HTML sur toutes les `<img>` |
| `decoding="async"` | Décodage non-bloquant |
| `dns-prefetch` | YouTube & cdnjs pré-résolus |
| `preconnect` | Google Fonts & Gstatic |
| Iframe YouTube différée | Embed injecté uniquement au clic |
| Format WebP | ~70% plus léger que JPEG/PNG |
| `will-change: transform` | Accélération GPU du carousel |

---

## 📋 Sections de la page

| # | Section | ID | Description |
|---|---|---|---|
| 1 | Loader | `#loader` | Splash screen animé |
| 2 | Navbar | `nav` | Barre fixe logo + badge |
| 3 | Hero | `.hero` | Intro plein écran |
| 4 | Stats | `.stats-strip` | Chiffres clés |
| 5 | Avant/Après | `#avant-apres` | 2 sliders comparatifs |
| 6 | Album Chantier | `#chantier` | Carousel 70 photos |
| 7 | Album Inauguration | `#inauguration` | Carousel 10 photos |
| 8 | Vidéo | `#video` | YouTube lazy embed |
| 9 | Impact | `#impact` | Citation & description |
| 10 | Timeline | — | 4 étapes du projet |
| 11 | Team | — | Membres de l'équipe |
| 12 | Sponsors | — | Grille des partenaires |
| 13 | Instagram | — | CTA réseau social |
| 14 | Footer | `footer` | Logo + copyright |
| — | Lightbox | `#lb` | Overlay photo (global) |

---

## 🚀 Déploiement

Fichier HTML statique — aucun backend requis.

```bash
# GitHub Pages
# Activer Pages depuis Settings > Pages > branch main / root

# Netlify / Vercel
# Drag & drop du dossier dans l'interface web

# Serveur local
npx serve .
# ou
python3 -m http.server 8080
```

> ⚠️ Les dossiers `Image_chantiller_psc/` et `Image_journee/` doivent être **à la même racine** que le fichier HTML.

---

*Projet réalisé dans le cadre du Programme de Projet sociaux culturel (PSC) · Tunisie*  
*Page développée en HTML / CSS / JS vanilla · Aucun framework · Aucune dépendance locale*
