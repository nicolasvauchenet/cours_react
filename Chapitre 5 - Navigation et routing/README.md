# Chapitre 5 — Navigation et routing

Une application sans navigation, c’est une maison sans portes : tout est là, mais on ne peut aller nulle part.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Comprendre le rôle du **routing** dans une application React.
- Configurer et utiliser **React Router** pour gérer plusieurs vues.
- Créer des **routes imbriquées** et des **liens dynamiques**.
- Mettre en place des **redirections** et des **protections de routes** (authentification).
- Structurer une architecture de navigation claire et maintenable.

---

## Partie 1 — Comprendre le routing côté client

### 1.1 D’un site multipage à une application SPA

- Avant React : navigation basée sur le rechargement complet de la page.
- Avec React : changement d’état sans rechargement global (Single Page Application).
- Le router gère l’historique et les transitions d’URL côté client.

> Pourquoi l’URL doit-elle continuer à signifier quelque chose dans une application qui ne recharge jamais la page ?

### 1.2 Les fondations de React Router

- `BrowserRouter` : le conteneur racine qui gère l’historique.
- `Routes` et `Route` : le cœur de la définition des pages.
- `Link` et `NavLink` : la navigation déclarative, sans `window.location`.

> Le router devient la **colonne vertébrale** de l’application : il relie les composants aux intentions de navigation.

### 1.3 Les paramètres et les routes dynamiques

- `:id` ou `:slug` : capturer des variables dans l’URL.
- `useParams()` : récupérer les paramètres dans un composant.
- Bonnes pratiques : garder des URLs lisibles et sémantiques.

> Exercice : afficher la fiche d’un personnage ou d’un produit à partir de son ID.

---

## Partie 2 — Routes imbriquées et hiérarchie des vues

### 2.1 Routes enfants et layouts

- Les routes peuvent être **imbriquées** dans une arborescence.
- Le concept de **layout** permet de mutualiser une structure (menu, header, footer).
- Exemple : `/dashboard` contient `/dashboard/profile` et `/dashboard/settings`.

> Cette structure rend le code plus modulaire et la navigation plus fluide.

### 2.2 Le composant `<Outlet />`

- `<Outlet />` sert de “trou” pour afficher la route enfant.
- Il permet de composer plusieurs vues à partir d’un squelette commun.
- Le router devient ainsi un **outil de composition UI**.

> Visualiser la navigation comme une **arborescence de contextes**, non comme une suite de pages figées.

---

## Partie 3 — Redirections et garde de routes

### 3.1 Gérer les redirections

- `Navigate` permet de rediriger vers une autre route.
- Cas typiques : après une connexion, après un logout, après une erreur.
- Redirections conditionnelles selon l’état de l’application.

> Le routing réagit aux décisions de votre logique métier.

### 3.2 Protéger les routes

- Créer un composant “ProtectedRoute” qui vérifie l’authentification.
- Si l’utilisateur n’est pas connecté, redirection vers `/login`.
- Reposer sur le contexte ou un hook d’authentification global.

> Exercice : implémenter un garde de route pour une section “Espace membre”.

---

## Partie 4 — Navigation avancée et gestion de l’état

### 4.1 Gestion de l’historique et navigation programmatique

- `useNavigate()` : déclencher une navigation depuis le code.
- Différence entre navigation déclarative (via `<Link />`) et impérative (via code).
- Exemple : rediriger après la soumission d’un formulaire.

### 4.2 Synchronisation du routing avec l’état global

- Conserver la cohérence entre les données et la vue actuelle.
- Relier les changements de routes aux événements du store (Redux, Context…).
- Cas d’usage : routing conditionnel selon le rôle utilisateur ou le contexte métier.

> Le routing devient un acteur de la logique applicative, pas seulement un outil d’affichage.

---

## Synthèse

La navigation est au cœur de l’expérience utilisateur : elle relie les intentions, les composants et les états.  
Maîtriser React Router, c’est apprendre à **orchestrer les transitions de contexte** au sein d’une même application.

- Le routing permet de structurer le code autour des vues et des intentions.
- Les routes imbriquées renforcent la modularité et la clarté du layout.
- Les redirections et gardes assurent la sécurité et la cohérence des parcours.

> Naviguer, c’est raconter une histoire dans le code : chaque route est un chapitre, chaque transition une intention.
