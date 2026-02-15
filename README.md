# KP Strategy — Site institutionnel

[![KP Strategy](assets/img/logo/kp-strategy-logo.svg)](https://kpstrategy.cm)

Site web professionnel du cabinet **KP Strategy**, cabinet pluridisciplinaire d'ingénierie financière et audit basé à Douala (Cameroun) avec une vocation panafricaine et internationale.

---

## 📋 Table des matières

1. [Présentation du projet](#-présentation-du-projet)
2. [Palette graphique officielle](#-palette-graphique-officielle)
3. [Architecture du site](#-architecture-du-site)
4. [Technologies utilisées](#-technologies-utilisées)
5. [Structure des fichiers](#-structure-des-fichiers)
6. [Installation et déploiement](#-installation-et-déploiement)
7. [Personnalisation](#-personnalisation)
8. [Maintenance](#-maintenance)
9. [Contact](#-contact)

---

## 🏢 Présentation du projet

**KP Strategy** est un cabinet de conseil spécialisé dans :

- L'ingénierie financière
- L'audit opérationnel et comptable
- La stratégie d'entreprise
- La fiscalité et la douane
- La supply chain
- Les ressources humaines
- Les systèmes d'information

Ce site a été conçu pour offrir une **vitrine professionnelle, moderne et performante**, adaptée à une audience internationale (entreprises, institutions, investisseurs).

### Objectifs

- ✅ Crédibiliser l'image du cabinet
- ✅ Présenter les 7 domaines d'expertise
- ✅ Générer des leads qualifiés
- ✅ Offrir une expérience utilisateur optimale (mobile, tablette, desktop, 4K)
- ✅ Garantir une maintenance simple et évolutive

---

## 🎨 Palette graphique officielle

Le design system du site repose sur **5 couleurs strictes**, appliquées de manière cohérente sur l'ensemble des pages :

| Élément | Couleur | Code HEX | Rôle |
|--------|--------|----------|------|
| **K stylisé (gauche)** | Bleu Roi / Bleu Électrique | `#0047AB` | Confiance, dynamisme, autorité |
| **Icône centrale (droite)** | Bleu Sarcelle / Émeraude | `#008080` | Modernité, innovation, croissance |
| **"STRATEGY"** | Gris Moyen | `#6C757D` | Lisibilité, neutralité, élégance |
| **"Sarl"** | Gris Clair | `#E9ECEF` | Hiérarchie, information secondaire |
| **Fond** | Blanc | `#FFFFFF` | Pureté, contraste, professionnalisme |

> ⚠️ **Aucune autre couleur n'est utilisée.** Les déclinaisons (light, hover) sont exclusivement dérivées de ces 5 teintes.

---

## 🗂 Architecture du site
│
├── index.html # Page d'accueil
├── 404.html # Page d'erreur 404
├── robots.txt # Contrôle des robots d'indexation
├── sitemap.xml # Plan du site pour SEO
├── manifest.json # Web App Manifest
│
├── services/ # Dossier des services
│ ├── index.html # Page mère des services
│ ├── gestion-entreprise.html
│ ├── strategie-commerciale.html
│ ├── veille-fiscale-douaniere.html
│ ├── strategie-financiere.html
│ ├── supply-chain.html
│ ├── ressources-humaines.html
│ └── audit-systemes-information.html
│
├── a-propos.html # Page À propos
├── contact.html # Page de contact
├── blog.html # Redirection vers blog externe
│
├── assets/ # Ressources statiques
│ ├── css/
│ │ ├── main.css # Design system, composants
│ │ └── layout.css # Grille, responsive, media queries
│ │
│ ├── js/
│ │ ├── core.js # Architecture principale
│ │ └── vendor/ # Bibliothèques tierces
│ │
│ ├── img/ # Images (logo, héros, services, clients)
│ │ ├── logo/
│ │ ├── hero/
│ │ ├── services/
│ │ └── clients/
│ │
│ └── docs/ # Documents téléchargeables (brochure)
│
└── README.md # Documentation (ce fichier)


---

## 💻 Technologies utilisées

| Technologie | Version | Usage |
|------------|---------|-------|
| HTML5 | — | Structure sémantique |
| CSS3 | — | Styles personnalisés |
| JavaScript ES6+ | — | Interactions (core.js) |
| Bootstrap 5.3 | Grid ONLY | Grille responsive |
| Font Awesome 6 | Gratuite | Icônes vectorielles |
| AOS | 2.3.1 | Animations au scroll |
| Google Fonts | — | Typographie Inter |

### Performance

- ✅ **Poids total** < 500 Ko (hors images)
- ✅ **Lazy loading** des images
- ✅ **Score Lighthouse** cible : ≥ 90
- ✅ **Responsive** : 320px → 4K
- ✅ **Accessibilité** : WCAG AA

---

## 📁 Structure des fichiers (détaillée)

### `assets/css/main.css`

**Design system complet** :
- Variables CSS (couleurs, ombres, espacements, transitions)
- Styles de base (reset, typographie)
- Composants (navbar, boutons, cards, footer)
- Utilitaires

### `assets/css/layout.css`

**Système de grille et responsive** :
- Conteneurs adaptatifs
- Breakpoints (mobile, tablette, desktop, wide, 4K)
- Media queries spécifiques
- Support impression / prefers-reduced-motion

### `assets/js/core.js`

**Architecture modulaire (Module Revelator)** :
- État global et configuration
- Navigation (scroll, active, dropdowns)
- Formulaires (validation, notification)
- Animations (compteurs, lazy loading)
- Performance (debounce, throttle, breakpoints)

---

## 🚀 Installation et déploiement

### Prérequis

- Un serveur web (Apache, Nginx, ou hébergement statique)
- Pas de base de données requise

### Installation locale

1. **Téléchargez** l'ensemble des fichiers
2. **Placez-les** à la racine de votre serveur web
3. **Vérifiez** les permissions (755 pour les dossiers, 644 pour les fichiers)

### Hébergement recommandé

- **Netlify** (gratuit, déploiement continu)
- **Vercel** (performance optimale)
- **GitHub Pages** (site statique)
- **Hébergement mutualisé** (cPanel, Plesk)

### Configuration du domaine

- Pointez votre nom de domaine vers votre hébergeur
- Activez le **HTTPS** (certificat SSL obligatoire)
- Vérifiez le fichier `robots.txt` et `sitemap.xml`

---

## 🎨 Personnalisation

### Logo

Le logo n'est **pas généré** par le code. Vous devez placer vos fichiers aux emplacements suivants :

assets/img/logo/kp-strategy-logo.svg # Version normale (fond blanc)
assets/img/logo/kp-strategy-logo-white.svg # Version footer (fond sombre)


### Images

| Emplacement | Usage |
|------------|-------|
| `assets/img/hero/` | Images de la section héro |
| `assets/img/services/` | Illustrations des services |
| `assets/img/clients/` | Logos des clients |
| `assets/img/about/` | Photos de l'équipe |
| `assets/img/og/` | Images pour réseaux sociaux |

### Contenus textuels

Les textes sont directement modifiables dans chaque fichier HTML.  
Les sections principales à personnaliser :

- `index.html` : accroche, services, témoignages
- `services/*.html` : descriptions détaillées
- `a-propos.html` : histoire, équipe, valeurs
- `contact.html` : coordonnées, FAQ

---

## 🔧 Maintenance

### Ajouter un nouveau service

1. Créez un fichier `services/nouveau-service.html`
2. Utilisez le modèle des pages existantes
3. Ajoutez le lien dans :
   - Le menu dropdown (`navbar`)
   - La page `services/index.html`
   - Le footer
4. Mettez à jour le `sitemap.xml`

### Modifier la palette de couleurs

Les couleurs sont centralisées dans `assets/css/main.css` :

```css
:root {
    --blue-royal: #0047AB;
    --teal-emerald: #008080;
    --gray-medium: #6C757D;
    --gray-light: #E9ECEF;
    --white: #FFFFFF;
}

Mettre à jour l'année de copyright
Le fichier core.js met automatiquement à jour l'année via la fonction updateCopyrightYear().
Aucune action manuelle n'est nécessaire.

📞 Contact
Équipe projet
Direction : Jean-Pierre KAMGA

Conception & développement : KP Strategy Digital

Support technique
Pour toute question technique concernant le site :

Email : tech@kpstrategy.cm

Téléphone : +237 699 658 789

Signalement d'erreurs
Utilisez le système de tickets ou contactez directement le webmaster.

📄 Licence
© 2026 KP Strategy. Tous droits réservés.

Le code source est la propriété exclusive du cabinet.
Toute reproduction, modification ou diffusion sans autorisation écrite est interdite.

Document généré le : 11 février 2026
Dernière mise à jour : 11 février 2026
Version : 2.0.0


---

## ✅ **PROJET COMPLET — 100% DES FICHIERS GÉNÉRÉS**

| Lot | Fichiers | Statut |
|-----|----------|--------|
| **Racine** | `index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `manifest.json` | ✅ |
| **CSS** | `main.css`, `layout.css` | ✅ |
| **JS** | `core.js` | ✅ |
| **Services (mère)** | `services/index.html` | ✅ |
| **Services (détail)** | 7 pages complètes | ✅ |
| **Pages principales** | `a-propos.html`, `contact.html`, `blog.html` | ✅ |
| **Documentation** | `README.md` | ✅ |

**Le site est prêt à être déployé.** 🚀

Voulez-vous que je regroupe **tous ces fichiers dans une archive ZIP** téléchargeable ?