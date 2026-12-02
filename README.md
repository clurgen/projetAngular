# projetAngular — « SnapFace », application Angular de formation

> Petite application de partage de photos (« face snaps ») réalisée en suivant un cours Angular : composants, routage et services.

![Angular](https://img.shields.io/badge/Angular-16-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.1-3178C6?logo=typescript&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white)

## Contexte

Projet de formation (septembre 2023), pris en main pour apprendre Angular. Cette compétence est ensuite utilisée en entreprise.

## Fonctionnalités

- Page d'accueil (landing page).
- Liste des « face snaps » (titre, description, date, nombre de « snaps », image, lieu optionnel).
- Page de détail d'un face snap (`/facesnaps/:id`).
- Bouton pour « snaper » / retirer son snap (compteur).
- Données fournies par un **service injectable** (`FaceSnapsService`), pas encore par une API.

## Stack technique

Angular 16, TypeScript 5.1, RxJS 7.8, SCSS, Angular CLI.

## Architecture

```
snapface/src/app/
├── Models/face-snap.model.ts
├── services/face-snaps.service.ts
├── landing-page/  face-snap-list/  face-snap/  single-face-snap/  header/
└── app-routing.module.ts
```

## Installation et lancement

```bash
cd snapface
npm install
npm start      # http://localhost:4200
```

(scripts Angular CLI standard — vérifier dans `snapface/package.json`.)

## Ce que ce projet m'a appris

- Composants, `@Input`, templates, directives, services et injection de dépendances.
- Routage et paramètres d'URL.
- Structure d'un projet Angular CLI.

## Pistes d'amélioration

- Passer aux composants autonomes (*standalone*) et aux *signals* des versions récentes.
- Remplacer les données statiques par une API HTTP (HttpClient + RxJS) ; formulaire d'ajout.
- Tests unitaires, accessibilité, déploiement de démonstration. [À COMPLÉTER : lien démo]
- Le dépôt contient un README à la racine et un README Angular dans `snapface/` : n'en garder qu'un.
