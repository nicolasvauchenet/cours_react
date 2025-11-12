# Chapitre 6 — Context et gestion d’état

Une application sans gestion d’état, c’est une mémoire de poisson rouge : tout change, rien ne se retient.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Comprendre le rôle du **state** dans une application React.
- Utiliser le **Context API** pour partager des données globalement.
- Mettre en place une architecture “**state + actions**” avec `useReducer`.
- Découvrir les bibliothèques modernes de gestion d’état (Redux Toolkit, Zustand, Recoil).
- Concevoir un store global propre, maintenable et extensible.

---

## Partie 1 — Comprendre le besoin d’un état global

### 1.1 Pourquoi partager l’état ?

- Identifier les limites du passage de props entre composants (“prop drilling”).
- Comprendre la différence entre état local et état global.
- Introduire la notion de **store** comme source de vérité unique.

> Exemple : un utilisateur connecté, un thème visuel, un panier e-commerce — autant de données partagées par toute
> l’application.

### 1.2 Cycle de vie et propagation

- Comment les composants accèdent à un même état sans duplication.
- Les risques de désynchronisation et les bonnes pratiques de propagation.
- Le rôle central du **Context** dans la circulation des données.

> “L’état, c’est la mémoire vivante de votre application.”

---

## Partie 2 — Context API : la base du partage d’état

### 2.1 Créer et fournir un contexte

- Utiliser `createContext()`, `Context.Provider` et `useContext()`.
- Comprendre le rôle du **Provider** comme point d’entrée du store.
- Définir des contextes séparés selon les domaines métier (auth, UI, data…).

> Exemple pratique : un `ThemeContext` qui gère la couleur du thème à l’échelle de l’application.

### 2.2 Consommer le contexte dans les composants

- Utiliser le hook `useContext()` pour accéder aux données globales.
- Éviter le re-render excessif via la découpe du contexte.
- Mettre en place une architecture claire : un fichier par contexte.

> Mise en pratique : créer un `UserContext` avec un utilisateur connecté et un bouton “Déconnexion”.

---

## Partie 3 — Réduire la complexité avec `useReducer`

### 3.1 La logique “state + actions”

- Comprendre la différence entre `useState` et `useReducer`.
- Implémenter un **réducteur** (reducer) pour gérer les transitions d’état.
- Organiser les actions : constantes, types, payloads.

> Exemple : gérer un panier d’achat avec `addItem`, `removeItem`, `clearCart`.

### 3.2 Combiner Context + Reducer

- Créer un store global basé sur le pattern “state + actions”.
- Fournir ce store via un `Context.Provider`.
- Structurer le code pour isoler la logique métier du rendu UI.

> Mise en pratique : construire un `CartContext` complet avec actions et affichage du panier.

---

## Partie 4 — Introduction aux bibliothèques modernes

### 4.1 Redux Toolkit

- Comprendre la philosophie Redux (store unique, actions, reducers).
- Découvrir Redux Toolkit : moins de boilerplate, plus de clarté.
- Configurer un store global avec `configureStore` et des “slices”.

> Mise en pratique : implémenter un mini-store Redux Toolkit pour le profil utilisateur.

### 4.2 Alternatives légères : Zustand et Recoil

- Zustand : une approche simple, sans Provider.
- Recoil : une architecture basée sur les **atoms** et la **réactivité**.
- Comparer les avantages selon la taille et la complexité du projet.

> “Chaque projet mérite son propre outil d’équilibre entre simplicité et puissance.”

---

## Synthèse

Gérer l’état, c’est orchestrer la mémoire du système :  
qui sait quoi, quand, et pourquoi.  
C’est ce qui relie les composants entre eux et donne à l’application sa cohérence interne.

- Le Context API permet un partage d’état natif et lisible.
- `useReducer` structure la logique métier en actions prévisibles.
- Redux Toolkit, Zustand ou Recoil élargissent ces principes pour des projets complexes.

> **Phrase clé :** maîtriser la gestion d’état, c’est donner à l’application une mémoire et une conscience.
