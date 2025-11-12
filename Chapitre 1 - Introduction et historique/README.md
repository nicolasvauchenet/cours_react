# Chapitre 1 — Introduction et historique

Révolution silencieuse du front-end, React a changé la manière dont les développeurs pensent et construisent les
interfaces.  
Avant lui, les frameworks cherchaient à **contrôler** le DOM ; React, lui, a choisi de **le décrire**.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Situer React dans l’évolution du développement front-end.
- Comprendre les principes fondamentaux du Virtual DOM et de l’approche déclarative.
- Distinguer une **bibliothèque** d’un **framework**.
- Identifier la philosophie et la communauté qui ont façonné React.
- Créer et exécuter un premier composant avec un environnement moderne (Vite).

---

## Partie 1 — Le contexte du développement front-end avant React

### 1.1 L’ère du DOM manuel

- Avant React, manipuler le DOM signifiait écrire du code impératif : `document.createElement`, `appendChild`,
  `innerHTML`.
- Les frameworks comme **jQuery** ou **Backbone** ont simplifié cette approche, mais sans résoudre la complexité
  croissante.
- Les applications web devenaient plus riches, mais aussi plus fragiles : gestion d’état dispersée, synchronisation
  pénible, effets de bord à gogo.

> **Discussion de départ :** qu’est-ce qui rendait le développement front-end si douloureux avant React ?

### 1.2 L’avènement du composant

- React introduit une idée simple : **tout est un composant**.
- Une interface n’est plus un ensemble de sélecteurs et d’événements, mais une **fonction du state**.
- Chaque partie de l’UI devient isolée, prévisible, testable.
- Ce modèle inspirera Angular (2+), Vue, Svelte, Solid et toute une génération d’outils modernes.

> **Exercice de réflexion :** repérez dans une page web quels éléments pourraient être transformés en composants.

---

## Partie 2 — Virtual DOM et approche déclarative

### 2.1 Comprendre le Virtual DOM

- Le **Virtual DOM** est une représentation légère de la page en mémoire.
- React compare (“diff”) la version précédente et la nouvelle, puis applique **uniquement les changements nécessaires**.
- Résultat : moins de manipulations directes du DOM, donc moins de bugs et de lenteur.

> **Démonstration :** observer la différence de performance entre du DOM natif et une mise à jour réactive.

### 2.2 L’approche déclarative

- Le développeur ne dit plus *comment* faire les choses, mais *ce que* doit être l’interface.
- Exemple :
    - Impératif : “crée un `<li>`, ajoute-le à la liste”.
    - Déclaratif : “rends cette liste d’éléments à partir d’un tableau”.
- Cela rapproche le front-end de la **programmation fonctionnelle** : pureté, immutabilité, composition.

> **Analogie :** un chef donne la recette, pas la séquence exacte des gestes du cuisinier.

---

## Partie 3 — React : une bibliothèque, pas un framework

### 3.1 Une philosophie minimaliste

- React ne cherche pas à tout faire : il se concentre sur **la vue**.
- Pas de routing, pas de gestion d’état globale, pas d’API intégrée — au départ du moins.
- C’est une **boîte à outils** à assembler selon les besoins, pas un carcan.

### 3.2 L’écosystème modulable

- À partir du noyau React, une galaxie d’outils s’est développée :
    - **React Router** pour la navigation.
    - **Redux / Zustand / Recoil** pour l’état global.
    - **Next.js** pour le rendu serveur.
- Cette modularité est la clé de sa longévité : React évolue sans s’enfermer.

> **Exemple :** comparer l’architecture d’une app React pure et d’une app Next.js.

---

## Partie 4 — L’écosystème et la communauté

### 4.1 Une communauté planétaire

- Maintenu par **Meta**, mais porté par une communauté ouverte.
- Documentation exemplaire, forums actifs, conférences, meetups, RFC publiques.
- React est devenu un **langage visuel universel** : utilisé dans le web, le mobile (React Native), le desktop (
  Electron) et la VR.

### 4.2 Une philosophie du futur

- React ne cesse d’évoluer : hooks, suspense, server components, concurrent rendering.
- Sa force : **repenser sans casser**, en maintenant la rétrocompatibilité.
- Chaque version pousse plus loin le concept de **programmation déclarative et composable**.

> **Citation :** “React n’est pas une bibliothèque de composants, c’est une bibliothèque d’idées.”

---

## Activités pratiques

- **Installation de l’environnement avec Vite** : création d’un projet minimaliste React moderne.
- **Premier composant “Hello World”** : introduction au JSX, au rendu et au hot reload.
- **Observation du comportement du Virtual DOM** : petite expérience sur le re-render.

---

## Synthèse

React a transformé le front-end en le rendant **prévisible, composable et déclaratif**.  
Il a redéfini la manière d’organiser les interfaces : non plus en éléments DOM, mais en **unités de sens**.

- Le DOM devient virtuel.
- L’interface devient une fonction.
- Le développeur devient un compositeur d’expériences.

> **À retenir :** React ne cherche pas à tout faire, mais à **faire mieux ce qui compte le plus** : afficher l’état du
> monde, proprement.

