# Partie 2 — Créer ses propres hooks

## 2.1 Pourquoi créer un hook personnalisé

Les hooks personnalisés permettent de **réutiliser de la logique entre plusieurs composants**, sans passer par les
anciens modèles lourds (HOC, render props).  
Ils sont un outil de **composition** : on assemble des comportements pour créer des interfaces cohérentes et modulaires.

> “Un hook personnalisé, c’est une fonction qui résume une idée de logique.”

Par exemple, si plusieurs composants ont besoin de gérer une fenêtre modale, un champ de saisie, ou une requête API,  
on peut extraire cette logique commune dans un hook dédié.

| Besoin récurrent                       | Exemple de hook personnalisé |
|----------------------------------------|------------------------------|
| Gérer un état booléen                  | `useToggle()`                |
| Interagir avec le stockage local       | `useLocalStorage()`          |
| Faire des appels API                   | `useFetch()`                 |
| Écouter un événement clavier ou souris | `useEventListener()`         |
| Gérer une minuterie ou un intervalle   | `useInterval()`              |

> Le nom d’un hook commence toujours par **`use`**, ce qui permet à React d’appliquer les règles des hooks.

---

## 2.2 Structure d’un hook personnalisé

Un hook personnalisé est une **fonction JavaScript** ordinaire,  
mais qui **appelle d’autres hooks React** (`useState`, `useEffect`, etc.) à l’intérieur.

```jsx
import {useState, useEffect} from "react";

function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        setLoading(true);
        fetch(url)
            .then((res) => res.json())
            .then(setData)
            .catch(setError)
            .finally(() => setLoading(false));
    }, [url]);

    return {data, loading, error};
}
```

> Ce hook peut ensuite être utilisé dans **n’importe quel composant**,  
> sans répéter la logique d’appel d’API à chaque fois :

```jsx
function App() {
    const {data, loading, error} = useFetch("https://api.example.com/users");

    if (loading) return <p>Chargement...</p>;
    if (error) return <p>Erreur : {error.message}</p>;
    return <pre>{JSON.stringify(data, null, 2)}</pre>;
}
```

---

## 2.3 Composition de hooks

Un hook personnalisé peut **utiliser d’autres hooks** : c’est le principe de la **composition fonctionnelle**.  
On peut combiner plusieurs comportements pour créer des abstractions plus riches.

```jsx
function useUserProfile(userId) {
    const {data, loading} = useFetch(`/api/users/${userId}`);
    const [visible, toggleVisible] = useToggle(true);

    return {user: data, loading, visible, toggleVisible};
}
```

Ce hook combine la logique d’un `useFetch` et d’un `useToggle`.  
Résultat : un code plus expressif et plus réutilisable, sans duplication.

> L’intérêt des hooks personnalisés, c’est de capturer un **concept de logique**, pas une simple fonction utilitaire.

---

## 2.4 Bonnes pratiques

- **Toujours commencer par `use`** → pour être reconnu comme un hook React.
- **Isoler les responsabilités** → un hook = une tâche bien définie.
- **Ne jamais altérer le DOM directement** → préférer `useRef` et `useEffect`.
- **Retourner un objet ou un tableau** → exposer un petit “API contractuel”.

| Mauvaise pratique                     | Bonne pratique                              |
|---------------------------------------|---------------------------------------------|
| Un hook fait tout                     | Un hook = une logique claire                |
| Variables globales dans le hook       | State interne ou props passées en paramètre |
| Manipulation du DOM sans effet propre | Utiliser `useRef`                           |
| Nom générique (`myHook`, `logicHook`) | Nom descriptif (`useTimer`, `useAuth`)      |

---

## Exercice de mise en pratique

Créez un hook `useLocalStorage` qui :

1. Stocke et lit une valeur dans le `localStorage`.
2. Synchronise automatiquement la valeur avec le state React.
3. Fournit une méthode `remove()` pour effacer la clé.
4. Est utilisé dans un composant de test (ex. : préférence de thème).

> Bonus : ajoutez une sérialisation JSON automatique pour les objets.

---

## En résumé

Les hooks personnalisés transforment la logique réactive en **composants mentaux réutilisables**.  
Ils favorisent la modularité, la lisibilité et la clarté du code.

| Avantage clé      | Description                              |
|-------------------|------------------------------------------|
| **Réutilisation** | Factorise la logique partagée            |
| **Clarté**        | Un hook exprime une idée précise         |
| **Composabilité** | Les hooks s’assemblent comme des briques |
| **Testabilité**   | Plus facile à isoler et à tester         |

> Créer ses propres hooks, c’est apprendre à écrire du code qui pense — et à enseigner cette pensée aux composants.
