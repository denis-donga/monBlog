# monBlog
Blog communautaire développé avec Laravel, React, TypeScript et Inertia.js. Une plateforme pour publier, découvrir et partager des articles.
# Blog communautaire

**Partagez vos idées, publiez vos articles et échangez avec une communauté.**

Blog communautaire est une application web qui permet aux utilisateurs de créer un compte, de publier des articles, de découvrir les publications des autres membres et de partager leurs idées autour de différents sujets.

## Fonctionnalités

- **Gestion des utilisateurs :** inscription, connexion et authentification.
- **Publication d'articles :** création, modification et suppression de ses propres articles.
- **Espace communautaire :** consultation des articles publiés par les membres.
- **Articles récents :** affichage des dernières publications.
- **Tableau de bord :** accès aux articles personnels et gestion de ses publications.

## Objectif du projet

Développer une plateforme de blogging collaborative offrant un espace simple et accessible pour favoriser le partage de connaissances, l'expression personnelle et les échanges entre utilisateurs.

## Technologies utilisées

- Laravel — Backend et gestion des routes.
- React.js — Interface utilisateur.
- TypeScript — Typage statique.
- Inertia.js — Communication entre Laravel et React.
- Tailwind CSS — Mise en forme et design.
- Ziggy — Utilisation des routes Laravel côté frontend.

## Installation

```bash
git clone https://github.com/VOTRE-USERNAME/VOTRE-REPOSITORY.git
cd VOTRE-REPOSITORY

composer install
npm install

cp .env.example .env
php artisan key:generate

php artisan migrate

npm run dev
php artisan serve
```

**Statut :** Projet en développement.
