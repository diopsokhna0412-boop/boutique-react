# boutique-react

Mini-boutique en React et TypeScript : un catalogue de produits, une recherche, un filtre par catégorie et un panier avec total, avec des prix affichés en francs CFA.

Projet réalisé dans le cadre de l'atelier 2 du cours « Développement front React avec TypeScript » (chapitre 2, Introduction à React). C'est la même boutique que l'atelier 1 (`boutique-ts`), réécrite avec React.

## Installation et lancement

```bash
npm create vite@latest boutique-react -- --template react-ts
cd boutique-react
npm install
npm run dev
```

Ouvrez ensuite l'adresse affichée dans le terminal (par exemple `http://localhost:5173/`).

## Commandes

| Commande        | Rôle                                                  |
| --------------- | ----------------------------------------------------- |
| `npm install`   | Installe les dépendances                              |
| `npm run dev`   | Lance le serveur de développement                     |
| `npm run build` | Vérifie les types et construit le projet dans `dist/` |

## Structure du projet

```text
boutique-react/
├── public/
│   └── favicon.svg           Icône de la page
├── src/
│   ├── components/
│   │   ├── BarreFiltres.tsx  Recherche et filtre par catégorie
│   │   ├── CarteProduit.tsx  Carte d'un produit
│   │   ├── Catalogue.tsx     Grille de cartes
│   │   ├── Entete.tsx        Titre et nombre d'articles
│   │   └── Panier.tsx        Lignes du panier et total
│   ├── App.tsx               Les trois états (panier, recherche, categorie)
│   ├── catalogue.ts          Les six produits (repris de l'atelier 1)
│   ├── index.css             Styles (repris de l'atelier 1)
│   ├── main.tsx              Point d'entrée de React
│   ├── outils.ts             formatPrix et autres outils (repris de l'atelier 1)
│   ├── panier.ts             Calculs du panier (repris de l'atelier 1)
│   └── types.ts              Types (repris de l'atelier 1)
├── .gitignore                Fichiers non envoyés sur GitHub (node_modules, dist)
├── .oxlintrc.json            Règles de l'outil de vérification du code (Oxlint)
├── index.html                Page de départ, contient <div id="root">
├── package.json              Dépendances et commandes npm
├── package-lock.json         Versions exactes des dépendances
├── README.md
├── tsconfig.json             Configuration de TypeScript (point d'entrée)
├── tsconfig.app.json         Configuration de TypeScript pour le code de l'application
├── tsconfig.node.json        Configuration de TypeScript pour les fichiers d'outils
└── vite.config.ts            Configuration de Vite
```

## Comparaison avec l'atelier 1

### 1. Combien de fois écriviez-vous `afficherPanier()` ou `afficherCatalogue()` dans l'atelier 1 ? Et dans l'atelier 2 ?

Dans l'atelier 1, je devais appeler `afficherPanier()` ou `afficherCatalogue()` après chaque modification : après l'ajout d'un produit, après « Retirer », au démarrage de la page, et il fallait aussi brancher `afficherCatalogue()` sur les événements de la recherche et du filtre. Dans l'atelier 2, je ne l'écris **jamais** (0 fois) : quand un état change avec `setPanier`, `setRecherche` ou `setCategorie`, React réaffiche tout seul les composants concernés. Un oubli d'appel ne peut plus laisser la page dans un état faux.

### 2. Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?

`types.ts`, `catalogue.ts`, `outils.ts`, `panier.ts` et le fichier de styles (`style.css` devenu `index.css`) sont identiques. Ils ne contiennent ni `document` ni `createElement` : ce sont des données, des calculs et du style, sans lien avec la façon dont la page est affichée. Dans l'atelier 1, j'avais séparé les calculs (`panier.ts`) de l'affichage (`main.ts`). Seul l'affichage a donc été réécrit, sous forme de composants.

### 3. Un avantage de React ressenti, et une difficulté

**Avantage** : le code est plus court et plus lisible. Une carte ou un panier s'écrit comme du HTML dans un composant, sans `createElement` ni `append`, et l'affichage se met à jour tout seul quand l'état change.

**Difficulté** : comprendre le chemin des données entre les composants. Pour qu'un clic dans `CarteProduit` modifie le panier qui est dans `App`, la fonction `ajouter` doit passer par `Catalogue` puis `CarteProduit` sous forme de props, avec les bons types à chaque niveau.

## Auteur

Djibril Diallo, 2026
