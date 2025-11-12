# Partie 1 — Les hooks intégrés

## 1.1 Comprendre la philosophie des hooks

Les **hooks** ont été introduits pour combler une limite fondamentale de React :  
les **composants fonctionnels** étaient simples, mais statiques — incapables de gérer un état ou un cycle de vie.  
Les **composants de classe**, eux, étaient puissants mais verbeux et peu réutilisables.

Les hooks ont donc réuni le meilleur des deux mondes :  
la **simplicité des fonctions** et la **puissance de la réactivité**.

> “Les hooks permettent à React d’être pleinement fonctionnel : tout devient une fonction qui se souvient.”

Un hook est une **fonction spéciale** qui “s’accroche” (to *hook into*) aux mécanismes internes de React :  
le state, le cycle de vie, le rendu, les références…

| Type de hook     | Exemple                  | Rôle principal                                          |
|------------------|--------------------------|---------------------------------------------------------|
| **État**         | `useState`               | Gérer les données locales d’un composant                |
| **Cycle de vie** | `useEffect`              | Exécuter du code en réaction aux changements            |
| **Référence**    | `useRef`                 | Accéder à une valeur persistante ou à un élément du DOM |
| **Mémoïsation**  | `useMemo`, `useCallback` | Optimiser les re-renders                                |
| **Personnalisé** | `useMyHook`              | Extraire et partager de la logique réutilisable         |

---

## 1.2 Les règles d’utilisation

Les hooks ne sont pas magiques, mais ils sont stricts.  
React impose deux règles essentielles :

1. **Toujours appeler les hooks au niveau supérieur**  
   Jamais dans une boucle, une condition ou une fonction imbriquée.  
   React s’appuie sur **l’ordre d’appel** des hooks pour les associer à leur état interne.
2. **Appeler les hooks uniquement dans des composants React ou dans d’autres hooks.**  
   Pas dans des fonctions ordinaires.

```jsx
// ✅ Correct
function Example() {
    const [count, setCount] = useState(0);
    return <button onClick={() => setCount(count + 1)}>+</button>;
}

// ❌ Incorrect : hook dans une condition
if (condition) {
    const [state, setState] = useState(); // Mauvais ordre d’exécution
}
```

> Ces deux règles garantissent la stabilité du système de hooks et la cohérence des rendus.

---

## 1.3 Pourquoi les hooks ont changé la donne

Avant les hooks, partager de la logique entre composants nécessitait :

- des **HOC** (Higher-Order Components) qui empilaient les couches,
- ou des **render props**, souvent verbeuses et difficiles à suivre.

Les hooks ont simplifié la logique en permettant une **composition naturelle** du code :  
une fonction = un comportement = un hook.

```jsx
// Exemple d’un hook personnalisé simple
function useToggle(initial = false) {
    const [value, setValue] = useState(initial);
    const toggle = () => setValue((v) => !v);
    return [value, toggle];
}

function Switch() {
    const [on, toggle] = useToggle();
    return <button onClick={toggle}>{on ? "ON" : "OFF"}</button>;
}
```

Ici, la logique du toggle est **indépendante** du composant :  
elle peut être réutilisée partout, sans duplication ni wrapper.

---

## Exercice de mise en pratique

Créez un hook `useCounter` qui :

1. Gère un compteur (`count`) et une fonction `increment`.
2. Permet d’ajouter une valeur dynamique (ex. `increment(5)`).
3. Fournit une fonction `reset` qui remet le compteur à zéro.
4. Est utilisé dans un composant `Counter`.

> Bonus : affichez la date de la dernière mise à jour du compteur.

---

## En résumé

Les hooks ont libéré React de la dualité “classes vs fonctions”.  
Ils rendent le code plus lisible, plus réactif et plus composable.

| Avantage clé        | Explication                                    |
|---------------------|------------------------------------------------|
| **Lisibilité**      | Code linéaire, proche de la logique humaine    |
| **Réutilisabilité** | Hooks personnalisés, partagés entre composants |
| **Simplicité**      | Plus besoin de classes ni de wrappers          |
| **Prévisibilité**   | L’ordre d’appel garantit la cohérence          |

> Les hooks ne sont pas une astuce : ils sont la forme naturelle du React moderne.  
> Grâce à eux, chaque fonction peut devenir un petit organisme réactif.
