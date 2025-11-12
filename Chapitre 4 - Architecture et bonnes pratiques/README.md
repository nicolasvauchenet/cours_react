# Chapitre 4 — Architecture et bonnes pratiques

Un bon code React, ce n’est pas seulement du JavaScript élégant : c’est une **architecture claire, cohérente et durable
**.  
Ce chapitre explore comment structurer un projet React moderne pour qu’il reste lisible, testable et évolutif, même
après des mois de développement.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Concevoir une **architecture modulaire** pour un projet React.
- Organiser les fichiers et composants selon leur rôle (pages, UI, logique, style).
- Comprendre et appliquer les **principes d’Atomic Design** et de **composition de composants**.
- Maîtriser les principales **stratégies de gestion du style** : CSS Modules, Styled Components, Tailwind CSS.
- Gérer les **états d’erreur et de chargement** de manière robuste et cohérente.
- Introduire **TypeScript** dans un projet React pour améliorer la fiabilité du code.

---

## Partie 1 — Structurer une application React

### 1.1 L’architecture de base

- Distinguer la logique métier, les composants visuels et les services.
- Architecture par **feature** ou par **type** (components, hooks, services, etc.).
- Séparation claire entre le **domaine**, la **présentation** et les **ressources**.

> “Une bonne architecture, c’est celle qu’on n’a pas besoin d’expliquer.”

### 1.2 Exemple d’arborescence

> L’objectif est de favoriser la **lisibilité** et la **réutilisation**.

---

## Partie 2 — Patterns de composition

### 2.1 Atomic Design

- 5 niveaux : **Atoms**, **Molecules**, **Organisms**, **Templates**, **Pages**.
- Logique de granularité : chaque niveau se construit à partir du précédent.
- Permet de concevoir des interfaces **cohérentes, testables et scalables**.

| Niveau   | Exemple React                 | Rôle principal                 |
|----------|-------------------------------|--------------------------------|
| Atom     | Button, Input                 | Composant basique et isolé     |
| Molecule | SearchBar (Input + Button)    | Composant combiné              |
| Organism | Header, Footer, CardList      | Ensemble fonctionnel complet   |
| Template | PageLayout, DashboardTemplate | Structure globale sans contenu |
| Page     | HomePage, ProfilePage         | Vue concrète et routée         |

> Atomic Design, c’est penser le front comme une biologie d’interfaces.

### 2.2 Patterns de composition React

- **Composition par props** : `children`, `render props`, composants de conteneur.
- **Composants contrôlés vs non contrôlés**.
- **Higher-Order Components** et **hooks partagés**.
- Découplage : favoriser l’inversion de dépendances entre logique et présentation.

> La composition est la clé de la maintenabilité : tout doit pouvoir se combiner.

---

## Partie 3 — Gestion du style

### 3.1 CSS Modules et Styled Components

- **CSS Modules** : portées locales, classes dynamiques, intégration simple.
- **Styled Components** : styles en JS, thématisation, variables dynamiques.
- Cas d’usage :
    - CSS Modules → projets simples ou legacy.
    - Styled Components → design system ou theming avancé.

### 3.2 Tailwind CSS

- Framework utilitaire : classes préconfigurées pour la mise en page et le design.
- Favorise la **rapidité** et la **cohérence visuelle**.
- Peut coexister avec d’autres approches.

> Tailwind, c’est un peu le “LEGO du style” : rapide à assembler, simple à maintenir.

---

## Partie 4 — Robustesse et typage

### 4.1 Gestion des erreurs et des loaders

- Créer des composants de **ErrorBoundary** pour intercepter les erreurs.
- Gérer les états `loading`, `error` et `empty` dans les composants asynchrones.
- Utiliser les **fallback UI** pour une expérience fluide.

### 4.2 Introduction à TypeScript

- Ajouter la sécurité du typage statique à React.
- Typage des props, des states, et des hooks personnalisés.
- Améliore la **documentation**, la **maintenance** et la **détection d’erreurs**.

> Le typage, c’est la rigueur au service de la clarté.

---

## Synthèse

Une application React bien architecturée repose sur **la clarté, la composition et la cohérence**.  
L’organisation du projet et la qualité des composants priment sur la quantité de code.

- Une architecture claire = un projet durable.
- Une composition maîtrisée = un code réutilisable.
- Un style cohérent = une identité visuelle forte.
- Un typage rigoureux = une confiance accrue.

> “Le code React n’est pas qu’un ensemble de composants — c’est une conversation entre eux.”
