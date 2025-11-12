# Chapitre 1 — Introduction et historique

Penser une interface, c’est décrire un état du monde.  
React a transformé cette idée en réalité pratique, en faisant du **front-end un langage de fonctions**.

---

## Contexte et raison d’être

Avant React, le développement front-end ressemblait à un champ de bataille entre **DOM**, **frameworks tout-en-un**, et
**bidouilles JavaScript**.  
Chaque interaction impliquait de manipuler directement des éléments HTML :  
ajouter, retirer, écouter, modifier… une gymnastique fastidieuse et fragile.

L’arrivée de frameworks comme AngularJS, Ember ou Backbone a tenté de mettre de l’ordre,  
mais au prix d’une **courbe d’apprentissage abrupte** et d’une **forte opinion sur la structure du code**.  
Chacun proposait sa manière “idéale” de tout gérer : le DOM, les données, la logique, la vue.

React, créé par **Jordan Walke** chez Facebook en 2013, prend le contre-pied :  
il ne cherche pas à tout faire.  
Il apporte une idée simple et puissante :
> *“L’interface est une fonction du state.”*  
> Autrement dit, si ton état change, ton interface se mettra à jour d’elle-même — sans qu’il soit nécessaire de tout
> rebrancher à la main.

Cette idée deviendra la base d’un écosystème entier : composants, hooks, déclarativité, et une communauté mondiale.

---

## Définition simplifiée

**React**  
Bibliothèque JavaScript orientée **composants**, conçue pour créer des interfaces utilisateur déclaratives et réactives.

**Composant**  
Bloc autonome d’interface — une fonction qui reçoit des données (**props**) et retourne du JSX.

**Virtual DOM**  
Copie virtuelle de l’arbre DOM qui permet à React d’optimiser les mises à jour à l’écran sans manipulation directe.

> **Image mentale :** React observe ton interface comme un miroir du monde, et ne retouche que les reflets qui changent.

---

## Place dans l’écosystème du web moderne

```console
Avant : HTML + CSS + jQuery → DOM manuel → bugs, lenteur, incohérence  
Après : React → composants → Virtual DOM → état = interface
```

React s’inscrit dans une logique de simplification et de standardisation du front-end.  
Là où le code impératif dominait, React introduit une **approche déclarative et prévisible**,  
préfigurant les pratiques modernes adoptées par Vue, Svelte, Solid ou Angular 2+.

---

## Pourquoi c’est important

| Sans React                           | Avec React                                 |
|--------------------------------------|--------------------------------------------|
| Manipulation directe du DOM          | Mise à jour automatique via le Virtual DOM |
| Code spaghetti, logique éparpillée   | Composants isolés et réutilisables         |
| Frameworks lourds et rigides         | Librairie légère, adaptable et évolutive   |
| Difficulté de test et de maintenance | Architecture claire et fonctionnelle       |

> En apprenant React, on apprend à **penser l’interface comme une donnée**, pas comme une suite d’actions.

---

## Une approche à la fois technique et culturelle

React n’est pas qu’un outil, c’est une **façon de raisonner le front-end** :

- **Déclaratif** : on décrit ce que l’on veut, React s’occupe du “comment”.
- **Composé** : tout est fonction ou sous-composant, favorisant la clarté.
- **Réactif** : quand les données changent, l’interface suit.
- **Ouvert** : l’écosystème est collaboratif, en perpétuelle amélioration.

> “React ne dicte pas, il dialogue.” — chaque projet choisit ses outils autour du noyau.

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section                        | Objectif principal                                           |
|--------|--------------------------------------------|--------------------------------------------------------------|
| 1      | Le contexte du front-end avant React       | Comprendre le besoin historique et les limites du DOM manuel |
| 2      | Virtual DOM et approche déclarative        | Saisir la révolution conceptuelle introduite par React       |
| 3      | React : une bibliothèque, pas un framework | Identifier la philosophie et la modularité du projet         |
| 4      | L’écosystème et la communauté              | Explorer la dynamique et la longévité de React               |

Chaque fiche approfondira ces aspects, avec des **exemples, démos et premières lignes de code**.

---

## En résumé

React est né d’un besoin de **simplicité et de clarté** dans un monde web devenu complexe.  
Il a déplacé le curseur du *“faire”* vers le *“décrire”*.

- Le DOM devient virtuel.
- L’interface devient une fonction.
- Le développeur devient un compositeur.

---

## Pour aller plus loin

- Jordan Walke, *Premiers prototypes de React chez Facebook* (2011–2013).
- Dan Abramov, *The Redux Journey* (blog posts).
- Documentation officielle : [https://react.dev/](https://react.dev/)
- Historique communautaire : *React: The Documentary* (2023).
