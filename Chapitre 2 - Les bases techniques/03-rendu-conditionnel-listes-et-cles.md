# Partie 3 — Rendu dynamique et listes

## 3.1 Le rendu conditionnel

Le **rendu conditionnel** permet d’afficher ou de masquer des éléments selon le state ou les props.  
C’est l’un des atouts majeurs de la logique déclarative de React :  
le code décrit *ce qu’on veut voir* dans chaque situation, sans jamais manipuler le DOM à la main.

> “En React, on ne cache rien : on décide simplement de ne pas le rendre.”

### Exemple : afficher ou masquer un message selon une condition

```jsx
function LoginStatus({isLoggedIn}) {
    return (
        <div>
            {isLoggedIn ? <p>Bienvenue !</p> : <p>Veuillez vous connecter.</p>}
        </div>
    );
}
```

On peut aussi utiliser l’opérateur logique `&&` pour des rendus plus compacts :

```jsx
{
    notifications.length > 0 && <p>Vous avez {notifications.length} nouveaux messages.</p>
}
```

| Méthode                  | Syntaxe                   | Cas d’usage principal                              |
|--------------------------|---------------------------|----------------------------------------------------|
| Ternary operator (`? :`) | Choix entre deux éléments | Afficher l’un ou l’autre contenu                   |
| Logical AND (`&&`)       | Condition courte          | Afficher un seul élément si la condition est vraie |
| Inline return            | Bloc if dans le composant | Cas complexes nécessitant plus de logique          |

> Le rendu conditionnel remplace les “if DOM + CSS” par une écriture claire et expressive.

---

## 3.2 Rendu de listes

Afficher plusieurs éléments similaires en React passe toujours par la méthode `.map()`.  
Chaque élément doit avoir une **clé unique (`key`)** pour aider React à identifier les changements dans la liste.

```jsx
function TodoList({todos}) {
    return (
        <ul>
            {todos.map((todo) => (
                <li key={todo.id}>{todo.text}</li>
            ))}
        </ul>
    );
}
```

> Sans `key`, React ne sait pas quel élément a changé, supprimé ou ajouté.  
> Résultat : re-rendus inutiles, pertes d’état ou comportements étranges.

### Bonnes pratiques pour les clés

1. Toujours préférer un **id unique** provenant des données.
2. Éviter `index` du tableau, sauf si la liste est statique.
3. Ne jamais utiliser une clé aléatoire générée à chaque rendu (comme `Math.random()`).

---

## 3.3 Combiner conditions et listes

Il est fréquent de combiner logique conditionnelle et rendu en liste.  
Exemple : afficher un message si la liste est vide.

```jsx
function ShoppingList({items}) {
    if (items.length === 0) {
        return <p>Aucun article dans la liste.</p>;
    }

    return (
        <ul>
            {items.map((item) => (
                <li key={item.id}>{item.name}</li>
            ))}
        </ul>
    );
}
```

> L’idée : le rendu s’adapte toujours à l’état du monde, sans jamais forcer le DOM.

---

## Exercice de mise en pratique

Créez un composant `TaskList` :

1. Il reçoit une prop `tasks` (un tableau d’objets `{ id, title, done }`).
2. Il affiche une liste avec un texte barré pour les tâches terminées.
3. Si aucune tâche n’est fournie, affiche “Aucune tâche pour aujourd’hui”.

> Bonus : ajoutez un bouton pour filtrer les tâches terminées.

---

## En résumé

Le rendu conditionnel et les listes permettent de **faire vivre l’interface** à partir des données.  
Chaque changement du state ou des props se reflète instantanément dans le rendu.

| Concept          | Rôle principal                     | Avantage clé                     |
|------------------|------------------------------------|----------------------------------|
| **Conditionnel** | Adapter le rendu selon l’état      | Interfaces plus intelligentes    |
| **Listes**       | Générer des éléments dynamiquement | Boucles visuelles élégantes      |
| **Keys**         | Identifier chaque élément unique   | Performance et stabilité accrues |

> React ne “met à jour” l’écran que quand c’est nécessaire :  
> il reconstruit la vue, mais avec l’efficacité d’un chirurgien.
