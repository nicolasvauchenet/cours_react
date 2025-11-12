# Chapitre 6 — Context et gestion d’état

La mémoire d’une application, c’est son état : sans lui, tout recommence à chaque clic.

---

## Contexte et raison d’être

Au départ, React a été conçu pour gérer l’**état local** d’un composant :  
un champ de formulaire, une liste affichée, un compteur.  
Mais à mesure que les applications se sont complexifiées, un problème est apparu :  
**comment partager ces données entre plusieurs composants éloignés ?**

On a alors vu apparaître le fameux **prop drilling** — le passage de données de parent en enfant,  
jusqu’à des niveaux absurdes d’imbrication.  
Le code devenait fragile, illisible, difficile à maintenir.  
Pour y remédier, React a introduit le **Context API**, permettant de créer un **espace de données global** accessible
partout dans l’arbre de composants.

> Avant : des props passées de main en main.  
> Après : un contexte unique, partagé, cohérent.

Puis sont venus les besoins de **logique plus structurée** : gérer plusieurs types d’actions, suivre les transitions,  
déboguer l’évolution du state.  
C’est ici qu’interviennent `useReducer`, Redux Toolkit, ou encore Zustand : des outils qui donnent à votre application
une véritable **mémoire organisée**.

---

## Définition simplifiée

**État (state)**  
L’ensemble des données qui décrivent la situation actuelle d’une application (utilisateur, thème, formulaires, etc.).

**Context API**  
Un système intégré à React pour partager un état global sans devoir le propager manuellement.

**Reducer**  
Une fonction qui décrit comment un état évolue en fonction d’une action.

**Store**  
L’endroit où le state et ses règles de mise à jour sont centralisés.

> “Le state, c’est le cerveau. Le Context, c’est le système nerveux.”

---

## Place dans l’écosystème ou le cycle d’apprentissage

```console
[Hooks et logique réactive] → [Context et gestion d’état] → [Architecture applicative avancée]
```

Après avoir appris à manipuler les Hooks (`useState`, `useEffect`, `useMemo`...),  
le développeur apprend ici à **penser globalement**.  
Le Context relie les composants entre eux, `useReducer` leur donne une cohérence logique,  
et les bibliothèques externes amènent de la **scalabilité** pour les projets plus ambitieux.

---

## Pourquoi c’est important

| Sans gestion d’état global               | Avec gestion d’état globale            |
|------------------------------------------|----------------------------------------|
| Données dupliquées dans chaque composant | Source de vérité unique                |
| Prop drilling laborieux                  | Données accessibles partout facilement |
| Difficulté à maintenir la cohérence      | Synchronisation automatique            |
| Re-renders excessifs                     | Contrôle fin et performance optimisée  |
| Code fragile et dispersé                 | Architecture claire et prévisible      |

> L’état partagé, c’est ce qui transforme une simple interface en un système cohérent.

---

## Une approche à la fois technique et culturelle

Apprendre à gérer l’état, c’est apprendre à **penser en systèmes** :  
les données ne sont plus locales, mais interconnectées.  
Chaque changement peut influencer d’autres composants — il faut donc structurer le flux avec rigueur.

- **Clarté** : centraliser pour mieux comprendre.
- **Précision** : éviter les re-renders inutiles.
- **Prévisibilité** : contrôler comment et pourquoi l’état change.

> “Le state, c’est l’âme de votre application : invisible, mais toujours présente.”

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section                     | Objectif principal                            |
|--------|-----------------------------------------|-----------------------------------------------|
| 1      | Comprendre le besoin d’un état global   | Identifier les limites du passage de props    |
| 2      | Context API : la base du partage d’état | Créer et consommer un contexte React          |
| 3      | Réduire la complexité avec `useReducer` | Structurer la logique de mise à jour du state |
| 4      | Introduction aux bibliothèques modernes | Découvrir Redux Toolkit, Zustand et Recoil    |

Chaque fiche propose un **exemple concret** et une **mise en pratique guidée** pour appliquer ces concepts.

---

## En résumé

La gestion d’état est la fondation invisible d’une application React moderne.  
C’est elle qui relie les composants, garantit la cohérence et rend le comportement prévisible.

- Le Context supprime le chaos du prop drilling.
- `useReducer` donne une structure aux changements d’état.
- Les bibliothèques modernes étendent ces principes à grande échelle.

> Maîtriser le state, c’est donner une mémoire durable à votre interface.

---

## Pour aller plus loin

- **Dan Abramov — “You Might Not Need Redux”** : réflexion sur le rôle réel de Redux dans React.
- **Documentation officielle React : Context** —
  [https://react.dev/reference/react/useContext](https://react.dev/reference/react/useContext)
- **Redux Toolkit Docs** — [https://redux-toolkit.js.org/](https://redux-toolkit.js.org/)
- **Zustand et Recoil** — alternatives modernes pour des stores plus légers.
