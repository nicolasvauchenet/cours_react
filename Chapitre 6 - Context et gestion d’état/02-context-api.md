# Partie 2 — Context API : la base du partage d’état

## 2.1 Comprendre le rôle du Context

Le **Context API** est une solution intégrée à React pour éviter le **prop drilling**.  
Il permet de **partager des données globalement**, sans avoir à les passer explicitement entre les composants
intermédiaires.  
Un **Provider** expose la donnée, et un **Consumer** (ou le hook `useContext`) la lit où qu’il soit dans l’arbre.

> “Le Context, c’est un haut-parleur : on parle une fois, tout le monde entend.”

### Objectifs pédagogiques

- Créer un contexte avec `createContext()`.
- Fournir une donnée via `Context.Provider`.
- Accéder à cette donnée avec `useContext()`.

---

## 2.2 Créer et fournir un contexte

La création d’un contexte se fait en trois étapes :

1. Créer le contexte.
2. Le fournir à l’arbre de composants via un **Provider**.
3. Le consommer dans n’importe quel composant enfant.

### Exemple : un `ThemeContext`

```jsx
import {createContext, useState, useContext} from "react";

const ThemeContext = createContext();

export function ThemeProvider({children}) {
    const [theme, setTheme] = useState("light");
    const toggleTheme = () => setTheme(theme === "light" ? "dark" : "light");

    return (
        <ThemeContext.Provider value={{theme, toggleTheme}}>
            {children}
        </ThemeContext.Provider>
    );
}

export function useTheme() {
    return useContext(ThemeContext);
}
```

Ce code définit un contexte global qui stocke le **thème actuel** et une fonction pour le changer.  
Tous les composants enfants peuvent accéder à `theme` et `toggleTheme()` sans passer de props.

---

## 2.3 Consommer le contexte dans un composant

```jsx
import {useTheme} from "./ThemeContext";

export function Header() {
    const {theme, toggleTheme} = useTheme();

    return (
        <header className={theme}>
            <h1>Bienvenue</h1>
            <button onClick={toggleTheme}>Changer le thème</button>
        </header>
    );
}
```

> Ici, `Header` utilise le contexte sans jamais recevoir de props.  
> Si le thème change, **tous les composants abonnés** au contexte sont re-rendus automatiquement.

---

## 2.4 Découper et organiser les contextes

Pour garder le code maintenable, il est recommandé de :

- Créer un **contexte par domaine métier** (authentification, interface, panier…).
- Centraliser les contextes dans un dossier `contexts/`.
- Exporter les hooks (`useAuth`, `useTheme`, etc.) pour simplifier leur utilisation.

> Chaque contexte devient une **mini-source de vérité** pour une partie du système.

---

## Mise en pratique

### Objectif

Créer un `UserContext` :

- Contenant les données d’un utilisateur (`name`, `email`).
- Avec une fonction `logout()` qui réinitialise l’utilisateur.
- Utilisé dans deux composants : `Header` (affiche le nom) et `Profile` (bouton de déconnexion).

```jsx
// Pseudo-code à compléter par l’apprenant
const UserContext = createContext();

export function UserProvider({children}) {
    const [user, setUser] = useState({name: "Marie", email: "marie@example.com"});
    const logout = () => setUser(null);
    return <UserContext.Provider value={{user, logout}}>{children}</UserContext.Provider>;
}
```

> Vérifiez que le nom de l’utilisateur s’affiche partout,  
> puis qu’il disparaît instantanément après un logout : bienvenue dans le monde de l’état global.

---

## En résumé

| Principe clé       | Effet direct                            | Valeur apportée                      |
|--------------------|-----------------------------------------|--------------------------------------|
| `createContext()`  | Crée un espace global de données        | Centralisation                       |
| `Context.Provider` | Expose la donnée aux composants enfants | Simplicité et cohérence              |
| `useContext()`     | Accès direct aux données globales       | Lecture fluide et sans prop drilling |

> **À retenir :** le Context API est le fondement de toute gestion d’état partagée.  
> Il transforme une arborescence de composants isolés en un organisme vivant et coordonné.
