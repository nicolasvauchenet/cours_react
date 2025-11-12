# Chapitre 2 — Les bases techniques de React

Avant de construire des architectures complexes, il faut comprendre les fondations.  
Ce chapitre plonge dans les **briques essentielles de React** : JSX, props, state, événements et hooks.  
C’est ici que le code devient interface — vivante, réactive et claire.

---

## Contexte et raison d’être

Une application React n’est rien d’autre qu’un ensemble de composants qui réagissent à des données.  
Pourtant, ces “composants” ne sont pas magiques : ils reposent sur des mécanismes simples — le JSX, les props et le
state.  
Apprendre ces bases, c’est apprendre **le langage du rendu dynamique**.

Avant React, chaque mise à jour de l’interface nécessitait une manipulation du DOM :  
un clic, un `innerHTML`, un bug.  
Le code devenait vite confus, fragmenté et fragile.  
Avec React, on ne manipule plus directement le DOM :  
on **décrit l’état du monde**, et React se charge d’en afficher la conséquence.

> “Une interface n’est pas une suite d’actions, c’est une fonction de l’état.”

Ce chapitre sert à comprendre cette philosophie à travers la pratique :  
comment le JSX transforme la syntaxe du HTML,  
comment les props transmettent des données,  
et comment le state donne vie à l’application.

---

## Définition simplifiée

**JSX**  
Extension de JavaScript permettant d’écrire du code visuellement proche du HTML, tout en profitant de la puissance du
langage.

**Props**  
Données en lecture seule transmises d’un composant parent à un enfant.

**State**  
Données internes à un composant, susceptibles d’évoluer dans le temps.  
Chaque modification du state provoque un nouveau rendu automatique.

> Astuce : JSX relie la logique à la présentation, et le state relie le temps à l’affichage.

---

## Place dans l’écosystème ou le cycle d’apprentissage

```console
[Syntaxe et composants] → [JSX, props, state, hooks] → [Architecture et réactivité avancée]
```

Les bases techniques constituent la **colonne vertébrale** de tout projet React.  
Elles préparent à comprendre la composition, la gestion d’état globale et le rendu conditionnel —  
les briques qui suivront dans les chapitres suivants.

---

## Pourquoi c’est important

| Sans ces bases                             | Avec JSX, props et state           |
|--------------------------------------------|------------------------------------|
| Manipulations DOM répétitives et verbeuses | Rendu automatique et propre        |
| Code fragmenté entre logique et HTML       | Code unifié et lisible             |
| Difficulté à synchroniser les données      | Comportement réactif et prévisible |
| Variables sans lien avec l’affichage       | Interface pilotée par le state     |

> Ces fondations permettent de créer des applications fiables, lisibles et maintenables — sans surcharge conceptuelle.

---

## Une approche à la fois technique et culturelle

- **Clarté** : React réunit la logique et la présentation, rendant le code plus expressif.
- **Réactivité** : tout changement d’état se reflète automatiquement dans l’interface.
- **Simplicité** : les composants deviennent des unités naturelles de pensée et de collaboration.

> Comprendre React, c’est comprendre comment transformer une idée en interface vivante.

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section           | Objectif principal                                  |
|--------|-------------------------------|-----------------------------------------------------|
| 1      | Comprendre JSX                | Écrire du code React clair et déclaratif            |
| 2      | Props, State et Événements    | Gérer les données et les interactions dynamiques    |
| 3      | Rendu dynamique et listes     | Produire du contenu conditionnel et répétitif       |
| 4      | Cycle de vie et hooks de base | Comprendre les réactions du composant dans le temps |

Chaque fiche approfondit un mécanisme essentiel de React à travers la pratique et l’expérimentation.

---

## En résumé

Les bases techniques de React forment le **langage fondamental** de toute application.  
Elles permettent de relier le code, les données et l’interface dans une même logique cohérente.

- JSX donne une forme visuelle au code.
- Les props et le state définissent le comportement de l’interface.
- Les hooks connectent les composants au cycle de vie de l’application.

> Maîtriser ces bases, c’est donner à React la capacité d’exprimer votre pensée en code.

---

## Pour aller plus loin

- Dan Abramov — *Introducing JSX* (React Blog, 2015)
- Documentation officielle : [https://react.dev/learn](https://react.dev/learn)
- Tania Rascia — *React Tutorial for Beginners*
- Scrimba & Frontend Masters : ateliers interactifs sur JSX et hooks
