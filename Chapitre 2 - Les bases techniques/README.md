# Chapitre 2 — Les bases techniques de React

Créer une interface, c’est composer des fonctions qui racontent un état.  
Ce chapitre introduit les briques fondamentales de React : le JSX, les composants, les props et le state — le cœur
battant de toute application.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Comprendre la syntaxe JSX et la logique déclarative de React.
- Créer des composants simples et leur transmettre des données via les **props**.
- Gérer des interactions dynamiques grâce au **state** et aux **événements**.
- Utiliser les hooks de base (`useState`, `useEffect`) pour gérer le cycle de vie des composants.
- Construire un mini-projet React complet (compteur ou to-do list interactive).

---

## Partie 1 — Comprendre JSX : le langage visuel de React

### 1.1 Qu’est-ce que le JSX ?

- Extension de JavaScript qui permet d’écrire du HTML directement dans le code.
- Représente en réalité des appels à `React.createElement()`.
- Facilite la lecture et la composition des composants.

> “JSX n’est pas du HTML dans du JS, c’est du JavaScript qui ressemble à du HTML.”

### 1.2 Les règles de base du JSX

- Un seul élément parent doit envelopper le rendu (`<div>` ou `<>…</>`).
- Les expressions JS s’intègrent entre `{}`.
- Les attributs HTML deviennent camelCase (`className`, `onClick`, `htmlFor`).

> Exemple typique : afficher une variable dans un paragraphe JSX.

### 1.3 Avantages du JSX

- Lisibilité accrue du rendu d’un composant.
- Intégration fluide du code et de la logique.
- Favorise une approche “UI = fonction(state)”.

> **Exercice :** réécrire un élément HTML simple (titre, bouton) en JSX et l’afficher via un composant React.

---

## Partie 2 — Props, State et Événements

### 2.1 Les Props : données en lecture seule

- Mécanisme pour transmettre des informations d’un composant parent à un composant enfant.
- Immuables : elles ne peuvent pas être modifiées dans le composant qui les reçoit.
- Permettent la réutilisabilité et la personnalisation.

> Exemple : un composant `<Button label="Valider" />` qui affiche dynamiquement son texte.

### 2.2 Le State : données internes et dynamiques

- Variable d’état propre à un composant.
- Se déclare avec le hook `useState()`.
- Chaque mise à jour du state provoque un **re-render** automatique du composant.

> Mini-exercice : créer un compteur qui s’incrémente à chaque clic.

---

## Partie 3 — Le rendu dynamique et les listes

### 3.1 Le rendu conditionnel

- Utiliser des opérateurs logiques (`&&`, `?:`) pour afficher ou masquer un élément.
- Permet de rendre des interfaces adaptatives selon le state.
- Exemple : afficher “Aucune tâche” quand la liste est vide.

> Exercice : afficher un message différent selon qu’un utilisateur est connecté ou non.

### 3.2 Les listes et les clés

- Rendre des listes avec `array.map()` dans le JSX.
- Chaque élément doit avoir une **clé unique** (`key` prop) pour éviter les conflits de rendu.
- Les clés permettent à React d’optimiser la réconciliation du Virtual DOM.

> Réflexion : pourquoi React a-t-il besoin d’une clé pour chaque élément ?

---

## Partie 4 — Le cycle de vie et les hooks de base

### 4.1 `useEffect` : la vie d’un composant

- Hook permettant d’exécuter du code **après le rendu**.
- Utilisé pour les effets de bord : API calls, timers, listeners…
- Accepte une dépendance : `useEffect(() => {...}, [variable])`.

### 4.2 Liens entre `useState` et `useEffect`

- `useState` stocke les données, `useEffect` réagit à leurs changements.
- Ensemble, ils reproduisent le **cycle de vie** des anciens composants de classe (`componentDidMount`,
  `componentDidUpdate`, `componentWillUnmount`).
- Bonne pratique : séparer les effets selon leur rôle.

> “Les hooks ne remplacent pas la logique, ils la rendent plus explicite.”

---

## Synthèse

Les bases de React reposent sur une idée simple : **le rendu découle directement de l’état**.  
JSX permet d’écrire des interfaces expressives,  
les props partagent les données,  
et les hooks rendent les composants vivants et autonomes.

- JSX relie la logique et la vue.
- Le state fait évoluer l’interface.
- Les hooks organisent la réactivité.

> React, c’est la fusion naturelle entre le JavaScript et le HTML : un langage commun entre l’intention et l’affichage.
