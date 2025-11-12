# Partie 3 — Redirections et garde de routes

## 3.1 Gérer les redirections

Certaines situations nécessitent de **rediriger automatiquement l’utilisateur** vers une autre page :  
connexion réussie, déconnexion, erreur 404, ou encore accès interdit.  
React Router propose pour cela le composant `<Navigate />`, qui déclenche une redirection immédiate.

> “Rediriger, c’est garder le cap même quand l’utilisateur se trompe de chemin.”

### Objectifs pédagogiques

- Savoir utiliser `<Navigate />` pour rediriger.
- Créer des conditions de navigation (succès, erreur, authentification).
- Maintenir une expérience fluide sans rupture visuelle.

---

## 3.2 Exemple de redirection conditionnelle

```jsx
import {Routes, Route, Navigate} from "react-router-dom";

function LoginPage({isAuthenticated}) {
    if (isAuthenticated) {
        return <Navigate to="/dashboard"/>;
    }

    return <h2>Page de connexion</h2>;
}

export default function App() {
    const isLogged = true;

    return (
        <Routes>
            <Route path="/login" element={<LoginPage isAuthenticated={isLogged}/>}/>
            <Route path="/dashboard" element={<h2>Bienvenue dans le tableau de bord</h2>}/>
            <Route path="*" element={<Navigate to="/login"/>}/>
        </Routes>
    );
}
```

> Ici, si `isAuthenticated` vaut `true`, l’utilisateur est redirigé directement vers `/dashboard`.  
> Le `*` en fin de définition intercepte toutes les routes inconnues pour les rediriger vers `/login`.

---

## 3.3 Protéger les routes : la logique de garde

Dans une application réelle, certaines pages doivent être **accessibles uniquement après authentification**.  
On peut créer un composant `ProtectedRoute` qui agit comme un **filtre** avant d’afficher la page.

### Exemple d’un garde de route

```jsx
import {Navigate} from "react-router-dom";

function ProtectedRoute({element, isAuthenticated}) {
    return isAuthenticated ? element : <Navigate to="/login"/>;
}

// Exemple d’utilisation
<Routes>
    <Route
        path="/dashboard"
        element={<ProtectedRoute isAuthenticated={user} element={<Dashboard/>}/>}
    />
</Routes>;
```

> Ce composant agit comme une **porte de sécurité** :  
> s’il n’y a pas de session valide, React Router renvoie automatiquement l’utilisateur vers la page de connexion.

---

## 3.4 Redirections programmatiques

Pour des cas plus dynamiques (après un clic, une validation de formulaire, ou une action asynchrone),  
on utilise le hook `useNavigate()`.

### Exemple de navigation après action

```jsx
import {useNavigate} from "react-router-dom";

function ContactForm() {
    const navigate = useNavigate();

    const handleSubmit = (e) => {
        e.preventDefault();
        // ... traitement du formulaire
        navigate("/merci");
    };

    return (
        <form onSubmit={handleSubmit}>
            <button type="submit">Envoyer</button>
        </form>
    );
}
```

> Avec `useNavigate()`, vous gardez le contrôle complet du parcours utilisateur,  
> sans dépendre uniquement de liens statiques.

---

## En résumé

| Principe clé     | Effet direct                        | Valeur apportée                   |
|------------------|-------------------------------------|-----------------------------------|
| `<Navigate />`   | Redirection déclarative             | Navigation fluide et cohérente    |
| `ProtectedRoute` | Vérifie l’accès aux pages sensibles | Sécurité et logique centralisée   |
| `useNavigate()`  | Navigation contrôlée par le code    | Flexibilité dans les interactions |

> **À retenir :** maîtriser les redirections et gardes, c’est transformer le router en
> **chef d’orchestre des parcours utilisateurs**.
