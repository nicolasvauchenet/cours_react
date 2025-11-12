# Chapitre 3 — Hooks et logique réactive

Les hooks sont le cœur battant de React moderne : ils permettent aux fonctions de **se souvenir, de réagir et d’évoluer
**.  
Avec eux, le code devient vivant — il pense en termes d’état, de dépendances et de cycles plutôt qu’en procédures.

---

## Contexte et raison d’être

Avant l’arrivée des hooks (React 16.8, 2019), les composants devaient être écrits sous forme de **classes** pour gérer
un état local ou un cycle de vie.  
Résultat : une logique souvent éclatée, difficile à réutiliser et à tester.

Les hooks ont simplifié tout cela.  
Ils ont introduit un modèle **fonctionnel et réactif**, où la logique d’un composant peut être exprimée avec de simples
fonctions.  
Ils rendent la **mémorisation, la synchronisation et la réutilisation** aussi naturelles que l’écriture d’une variable.

> “Les hooks ne sont pas une nouvelle API, ils sont une nouvelle manière de penser le temps dans le code.”

Les hooks permettent de :

- partager la logique entre composants sans HOC (Higher-Order Component) ni render props,
- mieux contrôler le moment où les effets se déclenchent,
- éviter la duplication, les bugs liés au cycle de vie, et les structures lourdes.

### Higher Order Component

Un HOC est une fonction qui prend un composant en entrée et renvoie un nouveau composant enrichi.

> Un HOC, c’est une fonction qui ajoute du comportement à un composant sans le modifier directement.

```jsx
function withLoading(Component) {
    return function EnhancedComponent({isLoading, ...props}) {
        if (isLoading) return <p>Chargement...</p>;
        return <Component {...props} />;
    };
}
```

Et on l’utilise ainsi :

```jsx
const UserListWithLoading = withLoading(UserList);
```

Ici, `withLoading` ajoute une fonctionnalité (affichage du chargement)  
à **n’importe quel composant** sans dupliquer le code.

---

### Les limites du HOC

Avant les hooks, c’était la principale méthode pour partager de la logique,  
mais elle avait plusieurs inconvénients :

- Empilements de HOC (“wrapper hell”) rendant le code difficile à lire.
- Perte de lisibilité dans les props transmises.
- Difficulté à suivre la logique entre plusieurs couches imbriquées.

---

### Pourquoi les hooks ont remplacé les HOC

Les hooks offrent une alternative **plus claire et plus fonctionnelle** :

- Ils évitent la duplication de logique.
- Ils ne modifient pas la hiérarchie des composants.
- Ils gardent la lisibilité du code tout en favorisant la réutilisation.

> Les HOC, c’est un peu comme les adaptateurs empilés d’un chargeur d’ordinateur.  
> Les hooks, eux, sont juste la bonne prise dès le départ.

---

## Définition simplifiée

**Hook**  
Fonction spéciale qui permet à un composant fonctionnel d’utiliser les fonctionnalités internes de React (state, effets,
références, etc.).

**Hook intégré**  
Hook fourni par React lui-même (`useState`, `useEffect`, `useRef`, `useMemo`, `useCallback`, etc.).

**Hook personnalisé**  
Hook défini par le développeur pour extraire ou mutualiser de la logique réutilisable entre plusieurs composants.

> En résumé : un hook, c’est une **fonction qui se souvient**.

---

## Place dans l’écosystème ou le cycle d’apprentissage

```console
[State & cycle de vie] → [Hooks & logique réactive] → [Context, store et performance]
```

Les hooks forment le **pont** entre la base du state et la gestion d’état avancée.  
Ils introduisent la notion de **logique réactive** : la capacité du composant à répondre aux changements de données et
d’environnement, sans réécrire son fonctionnement.

---

## Pourquoi c’est important

| Sans hooks                         | Avec hooks                              |
|------------------------------------|-----------------------------------------|
| Code de classe lourd et verbeux    | Fonctions simples et expressives        |
| Logique dupliquée entre composants | Logique réutilisable (custom hooks)     |
| Gestion du cycle de vie complexe   | Synchronisation fluide avec `useEffect` |
| Optimisations manuelles            | Mémorisation automatique (`useMemo`)    |

> Les hooks permettent d’écrire **moins de code**, mais un code **plus intelligent**.

---

## Une approche à la fois technique et culturelle

- **Fonctionnalité** : les composants deviennent de véritables entités réactives, capables de se souvenir et d’agir.
- **Simplicité** : on remplace les classes et les structures complexes par une logique purement fonctionnelle.
- **Réutilisation** : les hooks personnalisés favorisent une culture du partage et de la modularité.

> Comprendre les hooks, c’est adopter la **mentalité réactive** : observer, répondre, ajuster.

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section               | Objectif principal                                        |
|--------|-----------------------------------|-----------------------------------------------------------|
| 1      | Les hooks intégrés                | Découvrir et maîtriser `useRef`, `useMemo`, `useCallback` |
| 2      | Créer ses propres hooks           | Mutualiser la logique et factoriser les comportements     |
| 3      | La logique réactive en profondeur | Comprendre les dépendances et les re-renders              |
| 4      | Performance et outils             | Optimiser le rendu et profiler avec React DevTools        |

Chaque fiche approfondira un aspect clé du fonctionnement réactif : mémoire, dépendances, performances et modularité.

---

## En résumé

Les hooks incarnent la philosophie moderne de React : **la logique d’un composant est une fonction de son état et de son
environnement**.  
Ils permettent d’écrire du code plus clair, plus fluide et plus réutilisable.

- Ils remplacent les classes par la simplicité des fonctions.
- Ils unifient la logique du rendu et du cycle de vie.
- Ils ouvrent la voie à des architectures plus souples et performantes.

> “Les hooks, c’est le moment où React a cessé de décrire des interfaces, pour commencer à décrire la vie.”
---

## Pour aller plus loin

- *React Hooks – Introducing Hooks*, Dan Abramov, React Blog (2019)
- Documentation officielle : [https://react.dev/reference/react](https://react.dev/reference/react)
- Kent C. Dodds — *Advanced React Patterns*
- Tutoriel interactif : *Build your own custom hooks* (Scrimba / EpicReact)
