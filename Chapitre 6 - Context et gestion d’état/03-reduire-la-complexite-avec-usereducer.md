# Partie 3 — Réduire la complexité avec `useReducer`

## 3.1 Pourquoi aller au-delà de `useState` ?

Le hook `useState` est parfait pour des cas simples : gérer un compteur, un formulaire ou une modal.  
Mais dès que plusieurs variables doivent évoluer **ensemble** selon des actions complexes, le code devient vite
confus.  
C’est là qu’intervient **`useReducer`**, un hook inspiré du modèle de **Redux**, qui sépare clairement les **actions**
de la **logique de mise à jour**.

> “`useState` gère les émotions. `useReducer` gère les décisions.”

### Objectifs pédagogiques

- Comprendre le modèle `state + actions`.
- Écrire un reducer clair et pur (sans effets de bord).
- Organiser le code pour des transitions d’état prévisibles.

---

## 3.2 Le principe du reducer

Un **reducer** est une fonction qui :

1. Reçoit l’état actuel et une action.
2. Retourne un **nouvel état**.

C’est une manière prévisible de décrire **comment** l’état évolue selon **ce qui se passe**.

### Exemple de base

```jsx
function reducer(state, action) {
    switch (action.type) {
        case "increment":
            return {count: state.count + 1};
        case "decrement":
            return {count: state.count - 1};
        default:
            return state;
    }
}

function Counter() {
    const [state, dispatch] = useReducer(reducer, {count: 0});

    return (
        <>
            <p>Compteur : {state.count}</p>
            <button onClick={() => dispatch({type: "decrement"})}>–</button>
            <button onClick={() => dispatch({type: "increment"})}>+</button>
        </>
    );
}
```

> Ici, le reducer décrit **quoi faire** pour chaque type d’action.  
> Le composant n’a plus à gérer la logique : il **délègue la décision** à la fonction `reducer`.

---

## 3.3 Combiner Context et Reducer

Pour une application réelle, on combine souvent `useReducer` et `Context` :  
le reducer gère l’état, le contexte le rend accessible à tous les composants.

### Exemple : un `CartContext`

```jsx
import {createContext, useReducer, useContext} from "react";

const CartContext = createContext();

const initialState = {items: []};

function cartReducer(state, action) {
    switch (action.type) {
        case "ADD_ITEM":
            return {...state, items: [...state.items, action.payload]};
        case "REMOVE_ITEM":
            return {...state, items: state.items.filter((i) => i !== action.payload)};
        case "CLEAR":
            return initialState;
        default:
            return state;
    }
}

export function CartProvider({children}) {
    const [state, dispatch] = useReducer(cartReducer, initialState);
    return (
        <CartContext.Provider value={{state, dispatch}}>
            {children}
        </CartContext.Provider>
    );
}

export function useCart() {
    return useContext(CartContext);
}
```

> Ce modèle “Context + Reducer” est robuste :  
> il permet à toute l’application de manipuler un état partagé via des actions claires et typées.

---

## 3.4 Exemple d’utilisation dans un composant

```jsx
import {useCart} from "./CartContext";

export function Product({name}) {
    const {state, dispatch} = useCart();

    return (
        <div>
            <h3>{name}</h3>
            <button onClick={() => dispatch({type: "ADD_ITEM", payload: name})}>
                Ajouter au panier
            </button>
            <p>Panier : {state.items.join(", ")}</p>
        </div>
    );
}
```

> Chaque action suit le même schéma : un type clair, une donnée (`payload`), et une mise à jour automatique du state
> global.

---

## Mise en pratique

### Objectif

Créer un `TodoContext` avec :

- Un reducer gérant trois actions : `ADD_TODO`, `TOGGLE_TODO`, `CLEAR_ALL`.
- Un composant `TodoList` pour afficher les tâches.
- Un composant `TodoInput` pour ajouter une nouvelle tâche.

L’ensemble doit fonctionner sans `useState`, uniquement avec `useReducer` et `useContext`.

> **Défi bonus :** afficher le nombre total de tâches terminées en temps réel.

---

## En résumé

| Principe clé               | Effet direct                                  | Valeur apportée                 |
|----------------------------|-----------------------------------------------|---------------------------------|
| `useReducer()`             | Centralise la logique d’évolution de l’état   | Lisibilité et cohérence         |
| Pattern `state + actions`  | Décrit le comportement plutôt que le résultat | Prédictibilité du système       |
| Context + Reducer combinés | Partage d’un store structuré dans toute l’app | Architecture solide et scalable |

> **À retenir :** `useReducer` transforme la gestion d’état en un vrai moteur de logique,  
> où chaque changement devient une décision explicite plutôt qu’une réaction désordonnée.
