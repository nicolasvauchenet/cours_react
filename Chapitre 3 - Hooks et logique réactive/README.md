# Chapitre 3 — Hooks et logique réactive

Les hooks donnent à React sa véritable âme : ils permettent aux composants fonctionnels de
**penser, se souvenir et réagir**.  
Grâce à eux, la logique devient fluide, réutilisable et expressive — une nouvelle manière de coder sans lourdeur ni
répétition.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Comprendre la logique des **hooks intégrés** (`useRef`, `useMemo`, `useCallback`).
- Créer et utiliser des **hooks personnalisés** pour mutualiser la logique.
- Optimiser le rendu grâce à une gestion fine des **dépendances** et des **re-renders**.
- Détecter et corriger les problèmes de performance avec React DevTools.
- Structurer la logique réactive d’une application moderne.

---

## Partie 1 — Les hooks intégrés

### 1.1 Comprendre la philosophie des hooks

- Les hooks comme pont entre logique et rendu.
- Pourquoi ils remplacent avantageusement les classes.
- Les règles d’utilisation des hooks (`rules of hooks`).

> “Un hook, c’est une fonction qui se souvient de vivre.”

### 1.2 `useRef` : la mémoire cachée du composant

- Stocker des valeurs persistantes sans provoquer de re-render.
- Manipuler des éléments du DOM directement si nécessaire.
- Différence entre `useState` et `useRef`.

> Exemple : focus automatique sur un champ de formulaire.

### 1.3 `useMemo` et `useCallback` : maîtriser les performances

- Mémoriser des calculs ou des fonctions coûteuses.
- Comprendre la dépendance et l’identité des fonctions.
- Quand les utiliser… et quand **ne pas** les utiliser.

> “L’optimisation, c’est utile uniquement quand elle évite une vraie douleur.”

---

## Partie 2 — Créer ses propres hooks

### 2.1 Pourquoi et comment créer un hook personnalisé

- Extraire la logique réutilisable des composants.
- Convention : les hooks commencent toujours par `use...`.
- Exemple : `useFetch`, `useLocalStorage`, `useToggle`.

> Objectif : éviter le copier-coller, partager la logique.

### 2.2 Composition et mutualisation

- Un hook peut utiliser d’autres hooks : `useEffect`, `useMemo`, etc.
- Factoriser des comportements communs entre plusieurs composants.
- Créer des hooks “métier” (usePlayer, useAuth, useTheme...).

> L’abstraction dans React est fonctionnelle : elle naît du besoin de réutilisation.

---

## Partie 3 — La logique réactive en profondeur

### 3.1 Les dépendances et les re-renders

- Comment React décide de re-render un composant.
- Le rôle du Virtual DOM dans la comparaison des valeurs.
- Gestion précise du tableau de dépendances dans `useEffect`.

> “Chaque dépendance est une promesse que React surveille.”

### 3.2 Éviter les pièges de la réactivité

- Boucles d’effets infinies, dépendances manquantes ou inutiles.
- Méthodes pour diagnostiquer avec ESLint et DevTools.
- Bonnes pratiques : effets purs, data stable, découpage logique.

> “Un hook mal maîtrisé, c’est une boucle infinie qui dort en paix jusqu’à ton prochain build.”

---

## Partie 4 — Performance et outils

### 4.1 Optimiser le rendu

- Mémorisation des sous-composants avec `React.memo()`.
- Analyse des re-renders inutiles.
- Gestion des callbacks et des valeurs calculées.

> Une interface fluide, c’est d’abord un code prévisible.

### 4.2 React DevTools et profilage

- Utiliser le **Profiler** pour comprendre le cycle de rendu.
- Identifier les composants qui re-rendent trop souvent.
- Explorer le state et les hooks d’un composant en temps réel.

> Comprendre les performances, c’est comprendre comment React pense.

---

## Synthèse

Les hooks permettent à React d’être **vivant et conscient** :  
ils transforment les composants statiques en entités réactives, capables de mémoriser, d’apprendre et d’optimiser.

- `useRef` garde la mémoire.
- `useMemo` et `useCallback` gardent la performance.
- Les hooks personnalisés gardent la logique propre et réutilisable.

> Les hooks ne sont pas des outils : ce sont des réflexes de pensée pour écrire du code intelligent, lisible et humain.
