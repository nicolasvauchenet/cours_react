# Partie 4 — Robustesse et typage

## 4.1 Gérer les erreurs et les états transitoires

Une application React robuste ne se contente pas de “fonctionner” :  
elle **anticipe les erreurs**, gère les **états de transition** et reste **stable** même en cas d’imprévu.  
L’utilisateur ne doit jamais se retrouver face à un écran vide ou bloqué.

> “Le code parfait n’existe pas, mais le code résilient, oui.”

---

### Les trois états essentiels

Chaque composant asynchrone devrait gérer explicitement trois états :

| État      | Description                    | Exemple d’affichage       |
|-----------|--------------------------------|---------------------------|
| `loading` | Données en cours de chargement | Indicateur de chargement  |
| `error`   | Erreur lors de la récupération | Message clair et concis   |
| `success` | Données disponibles et valides | Rendu normal du composant |

```jsx
function UserProfile({userId}) {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        fetch(`/api/users/${userId}`)
            .then((res) => res.json())
            .then(setUser)
            .catch(setError)
            .finally(() => setLoading(false));
    }, [userId]);

    if (loading) return <p>Chargement...</p>;
    if (error) return <p>Une erreur est survenue.</p>;
    return <h2>{user.name}</h2>;
}
```

> L’objectif est d’offrir une expérience fluide, même quand le réseau ou le backend fait défaut.

---

### Les Error Boundaries

Les erreurs d’exécution dans React ne sont pas capturées automatiquement.  
Les **Error Boundaries** interceptent ces erreurs et affichent un contenu de secours.

```jsx
class ErrorBoundary extends React.Component {
    constructor(props) {
        super(props);
        this.state = {hasError: false};
    }

    static getDerivedStateFromError() {
        return {hasError: true};
    }

    componentDidCatch(error, info) {
        console.error("Erreur capturée :", error, info);
    }

    render() {
        if (this.state.hasError) {
            return <h2>Une erreur est survenue.</h2>;
        }
        return this.props.children;
    }
}
```

> Les Error Boundaries sont des garde-fous visuels : ils préviennent les crashs d’interface.

---

## 4.2 Typage et sécurité du code

JavaScript est flexible, mais cette liberté se paie souvent en **bugs silencieux**.  
L’introduction de **TypeScript** dans un projet React permet d’ajouter une **couche de vérification** dès la
compilation.

> “Le typage n’est pas une contrainte : c’est un filet de sécurité invisible.”

---

### Typage des props

TypeScript permet de définir le type attendu pour chaque prop d’un composant.

```tsx
type ButtonProps = {
    label: string;
    onClick: () => void;
    disabled?: boolean;
};

export const Button = ({label, onClick, disabled = false}: ButtonProps) => (
    <button onClick={onClick} disabled={disabled}>
        {label}
    </button>
);
```

> Les props deviennent auto-documentées, et l’autocomplétion dans l’IDE réduit drastiquement les erreurs.

---

### Typage des hooks

Le typage peut également s’appliquer aux hooks personnalisés.

```tsx
function useFetch<T>(url: string): {
    data: T | null;
    loading: boolean;
    error: Error | null;
} {
    const [data, setData] = useState<T | null>(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState<Error | null>(null);

    useEffect(() => {
        fetch(url)
            .then((res) => res.json())
            .then(setData)
            .catch(setError)
            .finally(() => setLoading(false));
    }, [url]);

    return {data, loading, error};
}
```

> Cette approche garantit la cohérence des types de données à travers toute l’application.

---

### Typage des contextes et stores

Dans un projet React professionnel, le **Context API** ou un **store global** (Zustand, Redux, Jotai…) bénéficient
grandement du typage.

```tsx
type Theme = "light" | "dark";
type ThemeContextType = { theme: Theme; toggleTheme: () => void };

export const ThemeContext = createContext<ThemeContextType | null>(null);
```

> Le typage structure la communication entre composants, évitant les confusions et les erreurs d’intégration.

---

## 4.3 Bonnes pratiques pour un code robuste

- Toujours prévoir un **état de repli** : loader, message d’erreur, valeur par défaut.
- Utiliser un **hook de gestion d’erreur** (`useErrorBoundary`, `useAsyncError`, etc.).
- Isoler les appels API dans des **services dédiés**.
- Éviter les chaînes de promesses imbriquées, préférer `async/await`.
- Documenter le comportement attendu des composants en cas d’échec.

> La robustesse, ce n’est pas d’éviter l’erreur — c’est de la transformer en expérience maîtrisée.

---

## Exercice de mise en pratique

1. Ajouter un composant `ErrorBoundary` global au projet.
2. Refondre les composants asynchrones pour qu’ils affichent systématiquement `loading`, `error` et `success`.
3. Introduire TypeScript sur au moins un composant et un hook personnalisé.
4. Vérifier que le projet compile sans avertissement de type.

> Bonus : écrire une documentation rapide (`ROBUSTESSE.md`) décrivant la stratégie d’erreurs et de typage du projet.

---

## En résumé

Rendre une application React robuste, c’est **préparer les imprévus avant qu’ils ne surviennent**.  
Le typage et la gestion d’erreur ne ralentissent pas le développement : ils **accélèrent la confiance**.

| Domaine          | Objectif principal                   |
|------------------|--------------------------------------|
| **Erreurs UI**   | Prévenir les crashs visuels          |
| **Chargements**  | Informer sans bloquer                |
| **Typage**       | Garantir la cohérence du code        |
| **Hooks et API** | Anticiper les données et les erreurs |

> “Un bon code React ne tombe pas en panne.  
> Il trébuche, se relève… et explique pourquoi.”
