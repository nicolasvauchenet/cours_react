# Partie 3 — La logique réactive en profondeur

## 3.1 Les dépendances et les re-renders

Chaque composant React est une **fonction pure du state et des props** :  
à chaque changement de ces données, React **re-render** le composant pour recalculer l’interface.  
Mais tous les changements ne devraient pas forcément déclencher un nouveau rendu.

La clé du problème se trouve dans la **gestion des dépendances**.  
Les hooks comme `useEffect`, `useMemo` ou `useCallback` utilisent des **tableaux de dépendances** pour déterminer  
**quand** ils doivent s’exécuter.

> “Le rendu est un coût ; les dépendances en sont la carte.”

---

### Comprendre les dépendances

Chaque hook observe les valeurs listées dans son tableau.  
Si l’une d’elles change entre deux cycles, le hook est réévalué.

```jsx
useEffect(() => {
    document.title = `Compteur : ${count}`;
}, [count]); // Le titre est mis à jour uniquement si `count` change
```

Ici, React compare la valeur précédente et la valeur actuelle de `count`.  
Si elles diffèrent, l’effet est relancé. Sinon, rien ne se passe.

> Oublier une dépendance, c’est ignorer un changement.  
> En ajouter trop, c’est déclencher trop de rendus.

---

### Les re-renders : amis ou ennemis ?

Un **re-render** n’est pas un problème en soi.  
Il devient problématique quand il est **inutile** — par exemple quand un composant se met à jour alors que rien
d’important n’a changé.

React fait déjà beaucoup pour éviter les re-renders coûteux :  
il compare le Virtual DOM avant d’appliquer des changements réels.  
Mais une gestion imprécise du state ou des props peut tout de même ralentir l’application.

| Mauvaise pratique                 | Conséquence                            | Solution                     |
|-----------------------------------|----------------------------------------|------------------------------|
| Recalculs à chaque rendu          | CPU inutilement sollicité              | `useMemo()`                  |
| Fonctions recréées à chaque rendu | Re-renders en cascade                  | `useCallback()`              |
| Effets sans dépendances précises  | Boucles infinies ou effets non désirés | Dépendances bien définies    |
| State global mal découpé          | Re-renders de composants non concernés | State local ou Context ciblé |

> Le re-render n’est pas un bug : c’est un signal. Il faut apprendre à l’écouter.

---

## 3.2 Diagnostiquer la réactivité

React fournit plusieurs outils pour **comprendre et contrôler la logique réactive**.

### Le hook `useDebugValue`

Utile dans les hooks personnalisés : il permet d’afficher des informations dans les DevTools.

```jsx
function useOnlineStatus() {
    const [online, setOnline] = useState(navigator.onLine);

    useEffect(() => {
        const handleChange = () => setOnline(navigator.onLine);
        window.addEventListener("online", handleChange);
        window.addEventListener("offline", handleChange);
        return () => {
            window.removeEventListener("online", handleChange);
            window.removeEventListener("offline", handleChange);
        };
    }, []);

    useDebugValue(online ? "🟢 En ligne" : "🔴 Hors ligne");
    return online;
}
```

> Grâce à `useDebugValue`, les DevTools affichent une info utile sur l’état du hook, facilitant le diagnostic.

---

### Outils de visualisation

1. **React Developer Tools (onglet Components)**  
   → Voir les props, states et hooks d’un composant en temps réel.
2. **React Profiler**  
   → Identifier les composants qui re-render le plus souvent.
3. **ESLint Plugin React Hooks**  
   → Analyse statique pour détecter les erreurs de dépendances.

---

## 3.3 Bonnes pratiques de logique réactive

- Toujours **déclarer explicitement les dépendances** d’un effet.
- Ne pas mettre dans le state ce qui peut être dérivé.
- Utiliser `useMemo` et `useCallback` pour stabiliser les valeurs entre deux rendus.
- Préférer la **composition de hooks** à la duplication de logique.
- Découper les composants : un petit composant rend moins souvent.

```jsx
// Mauvais : la fonction change à chaque rendu
<button onClick={() => setCount(count + 1)}>+</button>

// Bon : fonction stable entre les rendus
const increment = useCallback(() => setCount((c) => c + 1), []);
<button onClick={increment}>+</button>
```

---

## Exercice de mise en pratique

Reprenez votre mini-projet du compteur ou de la to-do list, et :

1. Ajoutez un hook `useRenderCount()` qui affiche dans la console le nombre de rendus du composant.
2. Optimisez le projet pour limiter les re-renders inutiles (`React.memo`, `useCallback`, `useMemo`).
3. Observez les changements via React DevTools.

> Bonus : implémentez un hook `usePerformanceLog()` pour mesurer le temps de rendu moyen d’un composant.

---

## En résumé

La logique réactive de React repose sur un principe d’**écoute intelligente** :  
chaque dépendance dit à React quand et pourquoi recalculer.  
Maîtriser cette mécanique, c’est écrire des composants à la fois souples, rapides et élégants.

| Concept clé     | Rôle principal                     |
|-----------------|------------------------------------|
| **useEffect**   | Synchroniser les effets extérieurs |
| **useMemo**     | Mémoriser des calculs coûteux      |
| **useCallback** | Stabiliser les fonctions           |
| **Dépendances** | Définir les conditions de réaction |
| **Profiler**    | Observer le comportement réel      |

> Comprendre la logique réactive, c’est passer du “je déclenche” au “je réagis”.  
> C’est le passage du code impératif au code vivant.
