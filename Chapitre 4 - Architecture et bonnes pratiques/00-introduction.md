# Chapitre 4 — Architecture et bonnes pratiques

Coder, c’est facile. **Bien structurer son code**, c’est un art.  
Une application React ne se juge pas seulement à sa fonctionnalité, mais à sa
**lisibilité, modularité et évolutivité**.  
Ce chapitre explore la manière de construire une base solide, où chaque fichier, composant et style trouve sa place.

---

## Contexte et raison d’être

React facilite la création d’interfaces, mais sans cadre clair, un projet peut rapidement devenir un
**labyrinthe de composants**.  
Fichiers entassés, logique dupliquée, styles éparpillés — tout cela rend la maintenance difficile.

L’objectif de ce chapitre est de redonner du **sens à la structure**.  
Il s’agit d’apprendre à penser un projet React comme un système organisé :  
chaque module a une responsabilité précise, chaque composant est une brique identifiable.

> “La propreté du code est invisible quand tout va bien… mais évidente quand tout casse.”

Les bonnes pratiques d’architecture ne concernent pas que la technique :  
elles traduisent une **façon de penser la collaboration**, la clarté et la longévité d’un projet.

---

## Définition simplifiée

**Architecture logicielle**  
Organisation rationnelle du code pour assurer la cohérence, la maintenabilité et la scalabilité d’une application.

**Pattern de composition**  
Façon d’assembler les composants pour exprimer une logique complexe à partir d’éléments simples.

**Atomic Design**  
Méthode de conception d’interfaces basée sur des niveaux de granularité (atomes, molécules, organismes…).

> L’architecture n’est pas un décor autour du code — c’est ce qui lui permet d’exister longtemps.

---

## Place dans l’écosystème ou le cycle d’apprentissage

```console
[Hooks & logique réactive] → [Architecture & bonnes pratiques] → [Context & gestion d’état globale]
```

Ce chapitre s’inscrit dans la continuité de la logique réactive.  
Après avoir appris à construire des composants intelligents, il s’agit maintenant de les **organiser intelligemment**.  
C’est la fondation de tout projet React professionnel, avant l’ajout du routing, du store ou du rendu serveur.

---

## Pourquoi c’est important

| Sans architecture claire                     | Avec architecture modulaire             |
|----------------------------------------------|-----------------------------------------|
| Dossiers désorganisés, code dupliqué         | Fichiers rangés par rôle ou par feature |
| Composants difficiles à maintenir            | Composants autonomes et cohérents       |
| Styles incohérents                           | Thématisation claire et réutilisable    |
| Bugs liés à la confusion des responsabilités | Logique isolée et testable              |

> L’architecture, c’est la structure mentale du projet — pas seulement celle du dossier `src/`.

---

## Une approche à la fois technique et culturelle

- **Technique :** savoir choisir une architecture adaptée à la taille et à la nature du projet.
- **Esthétique :** viser un code clair, minimaliste, sans redondance.
- **Collaborative :** écrire du code que d’autres peuvent lire, comprendre et prolonger.

> “Le code est un langage collectif : l’architecture en est la grammaire.”

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section              | Objectif principal                                             |
|--------|----------------------------------|----------------------------------------------------------------|
| 1      | Structurer une application React | Comprendre les logiques d’organisation de projet               |
| 2      | Patterns de composition          | Appliquer Atomic Design et la composition fonctionnelle        |
| 3      | Gestion du style                 | Découvrir et comparer CSS Modules, Styled Components, Tailwind |
| 4      | Robustesse et typage             | Gérer les erreurs, les loaders et introduire TypeScript        |

Chaque partie propose des exemples concrets, des schémas d’organisation et des mini-exercices de refonte de projet.

---

## En résumé

Une bonne architecture React repose sur
**des conventions claires, des composants cohérents et une logique bien découpée**.  
C’est elle qui permet à un projet de rester lisible, de grandir et de s’adapter.

- Une architecture bien pensée évite les dettes techniques.
- Une composition claire simplifie la maintenance.
- Des styles bien gérés garantissent la cohérence visuelle.
- Le typage et la gestion d’erreurs renforcent la robustesse.

> “Le beau code n’est pas celui qu’on admire, mais celui qu’on comprend immédiatement.”

---

## Pour aller plus loin

- Brad Frost — *Atomic Design* (ouvrage de référence).
- Kent C. Dodds — *How to Structure React Projects*.
- Documentation officielle : [https://react.dev/learn](https://react.dev/learn).
- OpenClassrooms — *Structurer une application React moderne*.
- Exemple GitHub : *Bulletproof React Architecture*.
