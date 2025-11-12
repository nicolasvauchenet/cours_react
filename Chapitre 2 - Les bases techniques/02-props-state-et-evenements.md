# Partie 2 — Props, State et Événements

## 2.1 Les Props : transmettre des données

Les **props** (abréviation de *properties*) permettent de **transmettre des données** d’un composant parent à un
composant enfant.  
Elles rendent un composant **paramétrable et réutilisable**, un peu comme une fonction qui reçoit des arguments.

> Une prop, c’est une donnée d’entrée. Le composant l’utilise, mais ne la modifie jamais.

```jsx
function Welcome(props) {
    return <h2>Salut, {props.name} !</h2>;
}

function App() {
    return (
        <>
            <Welcome name="Nicolas"/>
            <Welcome name="Alicia"/>
        </>
    );
}
```

Ici, `App` passe une prop `name` à `Welcome`.  
Chaque instance du composant reçoit une valeur différente, sans qu’il soit nécessaire de dupliquer le code.

| Concept clé       | Description                                    | Règle fondamentale         |
|-------------------|------------------------------------------------|----------------------------|
| **Props**         | Données transmises depuis le parent            | Lecture seule              |
| **Réutilisation** | Le même composant, des données différentes     | Code plus modulaire        |
| **Immutabilité**  | Les props ne se modifient jamais dans l’enfant | Prévisibilité et stabilité |

> Modifier une prop à l’intérieur d’un composant est une erreur de conception.

---

## 2.2 Le State : l’âme du composant

Si les props représentent les **entrées** d’un composant, le **state** en incarne la **vie interne**.  
C’est une donnée **modifiable**, propre à chaque instance du composant.

React fournit un hook pour gérer le state : `useState`.

```jsx
import {useState} from "react";

function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>Compteur : {count}</p>
            <button onClick={() => setCount(count + 1)}>+1</button>
        </div>
    );
}
```

À chaque clic, `setCount()` met à jour le state, et le composant est automatiquement **re-rendu**.  
Aucune manipulation du DOM n’est nécessaire : React gère la mise à jour.

| Fonction / Variable | Rôle                               |
|---------------------|------------------------------------|
| `count`             | Valeur actuelle du state           |
| `setCount`          | Fonction permettant de le modifier |
| `useState(0)`       | Initialise le state à `0`          |

> Le state est l’unité de réactivité : quand il change, l’interface suit.

---

## 2.3 Les événements : interaction entre l’utilisateur et le state

React simplifie la gestion des événements avec une syntaxe cohérente.  
On n’ajoute pas d’écouteurs manuellement : on **déclare** le comportement voulu dans le JSX.

```jsx
function Button() {
    const handleClick = () => {
        alert("Clic détecté !");
    };

    return <button onClick={handleClick}>Clique-moi</button>;
}
```

Les noms d’événements suivent la convention camelCase (`onClick`, `onChange`, `onSubmit`, etc.).  
Les fonctions associées deviennent des callbacks exécutés au moment voulu.

> Un événement déclenche souvent une mise à jour du state, ce qui entraîne une nouvelle version de l’interface.

---

## Exercice de mise en pratique

Créez un composant `ToggleText` qui :

1. Affiche un texte initial (“Clique pour afficher !”).
2. Affiche un autre texte après un clic (“Bravo, tu as cliqué !”).
3. Revient au texte initial au clic suivant.

> Bonus : affichez un compteur de clics total avec `useState`.

---

## En résumé

| Élément       | Description                                    | Mutabilité | Direction        |
|---------------|------------------------------------------------|------------|------------------|
| **Props**     | Données venant du parent                       | Non        | Descendante      |
| **State**     | Données internes au composant                  | Oui        | Locale           |
| **Événement** | Interaction utilisateur → mise à jour du state | —          | Bidirectionnelle |

- Les **props** font circuler les données.
- Le **state** donne vie à l’interface.
- Les **événements** relient l’humain au code.

> React, c’est l’art de faire dialoguer les données et les interactions sans jamais toucher au DOM.
