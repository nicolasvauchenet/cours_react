# Partie 4 — Performance et outils

## 4.1 Optimiser le rendu

L’optimisation en React, ce n’est pas “rendre le code plus rapide” —  
c’est **éviter de faire du travail inutile**.  
React est déjà performant par défaut, mais certaines situations peuvent provoquer des rendus en cascade.  
L’objectif est de repérer **ce qui change trop souvent** et d’empêcher **les recalculs inutiles**.

> “L’optimisation ne sert à rien si on ne sait pas ce qu’on optimise.”

---

### Mémoïsation des sous-composants

Par défaut, si un parent se re-render, tous ses enfants se re-render aussi.  
Pour éviter cela, on peut **mémoriser** un composant avec `React.memo()`.

```jsx
const Button = React.memo(function Button({onClick, label}) {
    console.log("Render du bouton :", label);
    return <button onClick={onClick}>{label}</button>;
});
```

> Grâce à `React.memo`, le composant ne sera re-rendu **que si ses props changent réellement**.

---

### Stabiliser les callbacks

Une fonction créée dans un composant change à chaque rendu,  
même si sa logique reste la même. Cela peut casser la mémoïsation.  
Solution : le hook `useCallback`.

```jsx
const handleClick = useCallback(() => {
    console.log("Clic !");
}, []);
```

> `useCallback` conserve la **même référence** de fonction tant que ses dépendances ne changent pas.

---

### Mémoriser les valeurs calculées

Certains calculs sont coûteux (tri, filtrage, requêtes locales).  
Le hook `useMemo` évite de les recalculer à chaque rendu.

```jsx
const filteredUsers = useMemo(() => {
    return users.filter((u) => u.active);
}, [users]);
```

> L’idée n’est pas de tout mémoïser, mais de cibler les vrais goulots d’étranglement.

---

### Optimiser le Virtual DOM

- Préférer **des clés (`key`) stables** pour les listes.
- Éviter les **objets ou fonctions inline** dans les props.
- Découper les composants en unités logiques et cohérentes.
- Utiliser `React.Fragment` pour éviter les nœuds inutiles dans le DOM.

---

## 4.2 Profilage et analyse avec React DevTools

L’optimisation n’a de sens que si elle est **mesurable**.  
React propose des outils puissants pour observer et analyser le cycle de rendu.

### Le Profiler

Le Profiler (onglet “Profiler” dans React DevTools) enregistre le **temps de rendu de chaque composant**.

- On peut voir **quels composants ont re-rendu**, et **pourquoi**.
- Chaque session indique le **temps total passé à peindre l’interface**.
- Les zones en rouge/orange signalent les composants les plus coûteux.

> C’est le stéthoscope de ton application React.

---

### Déboguer les dépendances

L’onglet “Components” affiche l’état et les hooks d’un composant en temps réel.  
On peut y repérer :

- des `useEffect` qui tournent trop souvent,
- des states qui changent à chaque saisie inutile,
- des fonctions qui se régénèrent sans raison.

```jsx
// Exemple de diagnostic
function ExpensiveComponent({value}) {
    useEffect(() => {
        console.log("Effet déclenché !");
    }, [value]); // Si `value` change souvent, l’effet sature la console
}
```

> Comprendre les dépendances, c’est maîtriser le flux invisible de React.

---

### ESLint React Hooks

L’extension officielle `eslint-plugin-react-hooks` détecte automatiquement :

- les dépendances manquantes,
- les effets mal structurés,
- les hooks appelés dans des conditions.

Installation :

```console
npm install eslint-plugin-react-hooks --save-dev
```

Configuration (exemple) :

```json
{
  "plugins": [
    "react-hooks"
  ],
  "rules": {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

---

## Exercice de mise en pratique

1. Profilez votre mini-projet dans React DevTools.
2. Identifiez les composants les plus lents (zones rouges dans le Profiler).
3. Optimisez avec `React.memo`, `useMemo`, ou `useCallback`.
4. Vérifiez que le rendu global est plus stable.
5. Notez les différences dans un journal d’observation.

> Bonus : mettez en place une mesure de performance avant/après et discute-en avec votre équipe.

---

## En résumé

L’optimisation en React, c’est **écouter la réactivité avant de la contrôler**.  
Le but n’est pas d’empêcher les rendus, mais de les rendre justes et nécessaires.

| Outil / technique | Rôle principal                       |
|-------------------|--------------------------------------|
| `React.memo`      | Empêche les re-renders inutiles      |
| `useCallback`     | Stabilise les fonctions              |
| `useMemo`         | Mémorise les valeurs calculées       |
| Profiler DevTools | Mesure le coût de rendu              |
| ESLint Hooks      | Vérifie la cohérence des dépendances |

> L’application performante n’est pas celle qui calcule vite,  
> mais celle qui **ne calcule que ce qu’il faut, quand il faut**.
