# ShopEase (Vue 3 + Vite)

Un site e-commerce (UI) basé sur **Vue 3** et **Vite**, stylé avec **Tailwind CSS** et utilisant **Iconify** pour les icônes.

## Aperçu

Le projet regroupe plusieurs sections prêtes à l’emploi :

- **Header** (menu responsive + navigation)
- **Hero** (bannière + CTA)
- **Products** (grille de produits + pagination/carosel)
- **Categories** (cartes de catégories)
- **Offers** (offres spéciales)
- **About** (présentation)
- **Contact** (formulaire + infos)
- **Footer** (liens + réseaux sociaux)

## Fonctionnalités

- Design responsive (mobile/tablette/desktop)
- Animations/effets via Tailwind (hover, transitions, shadow, etc.)
- Carousel/pagination des produits (calcul en fonction de la largeur d’écran)

## Stack technique

- **Vue 3**
- **Vite**
- **Tailwind CSS**
- **@iconify/vue** (icônes)

## Installation

```bash
npm install
```

## Lancer en mode développement

```bash
npm run dev
```

Ensuite ouvre l’URL affichée dans le terminal (généralement `http://localhost:5173`).

## Build (production)

```bash
npm run build
```

## Preview de la build

```bash
npm run preview
```

## Structure du projet

- `src/App.vue` : composition générale des sections
- `src/main.js` : création de l’app Vue
- `src/components/` :
  - `Header.vue`
  - `Hero.vue`
  - `Products.vue`
  - `Categories.vue`
  - `Offers.vue`
  - `About.vue`
  - `Contact.vue`
  - `Footer.vue`
- `src/assets/` : images utilisées dans l’interface
- `vite.config.js` : configuration Vite + Tailwind + plugin Vue

## Déploiement (conseils rapides)

Comme c’est une app front-end Vite, tu peux déployer facilement sur :

- **Vercel**
- **Netlify**
- **GitHub Pages** (souvent via adaptation/commande de build)

En général, il suffit de définir :

- Commande build : `npm run build`
- Dossier dist : `dist`

## Notes

- Le site semble être une maquette front-end (données produits/offres codées en dur dans les composants).

## Licence

Mets ici ta licence (ex: MIT). Si tu ne sais pas encore, laisse `UNLICENSED` ou ajoute une licence plus tard.
