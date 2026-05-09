# E-tool Market — Demo v2.0

> La marketplace des créateurs locaux certifiés de Pointe-Noire, République du Congo.

## 🚀 Déploiement Vercel (3 étapes)

### Option 1 — Interface Vercel (recommandé)
1. Créez un compte sur [vercel.com](https://vercel.com)
2. Cliquez **"Add New Project"** → **"Import Git Repository"**
3. Déposez ce dossier ou connectez-le à votre dépôt GitHub
4. Cliquez **Deploy** — votre site est en ligne en moins de 30 secondes ✅

### Option 2 — CLI Vercel
```bash
npm install -g vercel
cd etool-market/
vercel
# Suivez les instructions → votre URL est générée automatiquement
```

### Option 3 — GitHub + Vercel (CI/CD)
1. Poussez ce dossier sur un repo GitHub
2. Importez le repo dans Vercel
3. Chaque `git push` déclenche un déploiement automatique

---

## 📁 Structure du projet

```
etool-market/
├── index.html       ← Application complète (SPA)
├── vercel.json      ← Configuration Vercel
└── README.md        ← Ce fichier
```

L'application est un **Single Page App (SPA)** — tout tient dans `index.html`.  
Aucune dépendance externe autre que Google Fonts.

---

## 🗺️ Pages & Navigation

| Page | URL Hash | Description |
|------|----------|-------------|
| Accueil | `#home` | Hero, stats, à propos, guide, boutiques |
| Boutique | `#shop` | Catalogue produits, filtres, panier |
| Connexion | `#auth` | Login + Inscription (avec rôles) |
| Commandes | `#orders` | Liste des commandes + reçu détaillé |
| Contact | `#contact` | Formulaire + info boutiques |
| Profil | `#profile` | Infos perso, commandes, messages |

Navigation directe via URL : `votresite.vercel.app/#shop`

---

## ✨ Fonctionnalités

### UX & Interface
- ✅ SPA avec routing par hash URL
- ✅ Animations d'entrée de page (fade + slide)
- ✅ Reveal animations au scroll (IntersectionObserver)
- ✅ Splash screen au chargement
- ✅ Curseur personnalisé (desktop)
- ✅ Bouton scroll-to-top
- ✅ Tooltips système natif JS
- ✅ Notifications toast (succès / panier / erreur)
- ✅ Navigation mobile avec menu burger
- ✅ 100% Responsive (mobile, tablette, desktop)
- ✅ Support navigation clavier (tab, entrée, espace)
- ✅ Ctrl+K → focus recherche rapide
- ✅ Esc → ferme panneaux ouverts

### Commerce
- ✅ Catalogue produits filtrable (par catégorie, nom)
- ✅ Tri produits (prix, note, nom)
- ✅ Panier avec drawer latéral
- ✅ Ajout/suppression/quantité dans le panier
- ✅ Compteur de panier animé
- ✅ Affichage rupture de stock
- ✅ Promotions avec % de réduction

### Formulaires
- ✅ Validation formulaire connexion
- ✅ Validation formulaire inscription
- ✅ Sélecteur de rôle (Client / Vendeur)
- ✅ Indicateur de force du mot de passe
- ✅ Toggle visibilité mot de passe
- ✅ Formulaire contact avec compteur de caractères
- ✅ Upload fichier avec drag & drop
- ✅ Formulaire profil éditable

### Autre
- ✅ Mise à jour du titre de page par route
- ✅ Support boutons Précédent/Suivant du navigateur
- ✅ Styles d'impression (reçu imprimable)
- ✅ Anti-XSS headers (via vercel.json)
- ✅ Police Google Fonts (Cormorant Garamond + Syne + DM Sans)
- ✅ Scrollbar personnalisée

---

## 🎨 Design System

| Token | Valeur |
|-------|--------|
| Couleur primaire | `#E8631A` (Orange) |
| Fond | `#F7F4EE` (Ivoire chaud) |
| Texte | `#0E0E0E` (Charbon) |
| Police display | Cormorant Garamond |
| Police UI | Syne |
| Police corps | DM Sans |

---

## 🔧 Personnalisation rapide

### Modifier les boutiques
Dans `index.html`, cherchez `const SHOPS = [` et modifiez le tableau.

### Modifier les produits
Cherchez `const PRODUCTS = [` et ajoutez vos articles.

### Changer les couleurs
Les couleurs sont dans les variables CSS `:root { --orange: ... }` en début de fichier.

---

## 📱 Compatibilité

| Navigateur | Support |
|-----------|---------|
| Chrome 90+ | ✅ |
| Firefox 88+ | ✅ |
| Safari 14+ | ✅ |
| Edge 90+ | ✅ |
| Mobile Safari | ✅ |
| Chrome Android | ✅ |

---

## 📄 Licence

Projet propriétaire — E-tool Market © 2026.  
Tous droits réservés. Usage démo uniquement.

---

*Conçu avec soin à Pointe-Noire, République du Congo 🇨🇬*
