# Partie 4 — Introduction aux bibliothèques modernes

## 4.1 Pourquoi aller au-delà du Context ?

Le couple **Context + useReducer** suffit pour une application moyenne,  
mais devient vite difficile à maintenir dans les gros projets :  
chaque contexte doit être créé, combiné, et optimisé manuellement.  
Les bibliothèques modernes (Redux Toolkit, Zustand, Recoil) automatisent ces tâches et ajoutent des outils de
**traçabilité**, **performance** et **prévisibilité**.

> “Le Context, c’est bien. Le store, c’est mieux.”

### Objectifs pédagogiques

- Comprendre les limites du Context natif.
- Découvrir les concepts clés de Redux Toolkit, Zustand et Recoil.
- Savoir quand et pourquoi utiliser un gestionnaire d’état externe.

---

## 4.2 Redux Toolkit : la version moderne et simplifiée de Redux

Redux est la plus ancienne et la plus connue des solutions d’état global.  
Son problème historique : **trop de code pour peu d’effet**.  
Redux Toolkit corrige cela avec une API claire, des helpers et une intégration fluide avec React.

### Exemple de store Redux Toolkit

```jsx
import {configureStore, createSlice} from "@reduxjs/toolkit";
import {Provider, useDispatch, useSelector} from "react-redux";

const userSlice = createSlice({
    name: "user",
    initialState: {name: "Invité", logged: false},
    reducers: {
        login: (state, action) => {
            state.name = action.payload;
            state.logged = true;
        },
        logout: (state) => {
            state.name = "Invité";
            state.logged = false;
        },
    },
});

const store = configureStore({reducer: {user: userSlice.reducer}});

export function App() {
    return (
        <Provider store={store}>
            <Profile/>
        </Provider>
    );
}

function Profile() {
    const user = useSelector((state) => state.user);
    const dispatch = useDispatch();

    return (
        <div>
            <p>Bonjour {user.name}</p>
            <button onClick={() => dispatch(userSlice.actions.login("Alice"))}>
                Se connecter
            </button>
            <button onClick={() => dispatch(userSlice.actions.logout())}>
                Se déconnecter
            </button>
        </div>
    );
}
```

> Ici, tout est centralisé : les actions, la logique métier et le state.  
> Redux Toolkit gère les mutations internes de manière **immutable** sans effort.

---

## 4.3 Zustand : la simplicité absolue

Zustand est une alternative **minimaliste** à Redux :  
pas de provider, pas de contexte, pas de verbosité.  
Le store est créé comme un simple hook global.

### Exemple d’un store Zustand

```jsx
import {create} from "zustand";

const useUserStore = create((set) => ({
    name: "Invité",
    logged: false,
    login: (name) => set({name, logged: true}),
    logout: () => set({name: "Invité", logged: false}),
}));

function Header() {
    const {name, logged, login, logout} = useUserStore();

    return (
        <header>
            <p>Bonjour {name}</p>
            {logged ? (
                <button onClick={logout}>Déconnexion</button>
            ) : (
                <button onClick={() => login("Marie")}>Connexion</button>
            )}
        </header>
    );
}
```

> Aucun provider à déclarer, aucun dispatch à écrire : tout est local, réactif, et partageable.  
> Zustand est idéal pour les projets rapides ou les prototypes structurés.

---

## 4.4 Recoil : la logique atomique

Recoil, développé par Meta, propose une approche fondée sur les **atoms** (unités de state indépendantes).  
Chaque atom peut être lu, écrit, et combiné comme une variable réactive.

### Exemple d’atom Recoil

```jsx
import {atom, useRecoilState, RecoilRoot} from "recoil";

const counterAtom = atom({
    key: "counter",
    default: 0,
});

function Counter() {
    const [count, setCount] = useRecoilState(counterAtom);
    return (
        <div>
            <p>Compteur : {count}</p>
            <button onClick={() => setCount(count + 1)}>+</button>
        </div>
    );
}

export function App() {
    return (
        <RecoilRoot>
            <Counter/>
        </RecoilRoot>
    );
}
```

> Recoil offre une **granularité fine** : seuls les composants concernés sont re-rendus.  
> C’est un excellent choix pour les applications avec beaucoup de dépendances entre états.

---

## Mise en pratique

### Objectif

1. Reprendre le `CartContext` du chapitre précédent.
2. Le migrer vers **Zustand** en supprimant tout `Context` et `Reducer`.
3. Vérifier que les composants `ProductList` et `Header` réagissent toujours aux mises à jour du panier.

> **Défi bonus :** ajouter la persistance du panier dans `localStorage`.

---

## En résumé

| Outil / Approche      | Caractéristiques principales              | Usage recommandé                    |
|-----------------------|-------------------------------------------|-------------------------------------|
| **Context + Reducer** | Léger, intégré, idéal pour petits projets | Petites applications ou démos       |
| **Redux Toolkit**     | Structuré, traçable, puissant             | Applications complexes et scalables |
| **Zustand**           | Simple, sans Provider, rapide             | Projets moyens ou MVP               |
| **Recoil**            | Réactif, atomique, moderne                | Interfaces riches et dynamiques     |

> **À retenir :** la bonne gestion d’état n’est pas qu’une question de code,  
> c’est une question de **clarté, de performance et de sérénité**.
