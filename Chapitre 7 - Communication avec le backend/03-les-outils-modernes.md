# Partie 3 — Outils modernes : React Query et SWR

## 3.1 Du `fetch` manuel à la gestion automatique

Écrire du code avec `useState` et `useEffect` pour chaque appel d’API fonctionne bien… jusqu’à ce qu’il y en ait dix.  
Répéter la même logique (`loading`, `error`, `refetch`) devient vite **redondant**.  
Des bibliothèques comme **React Query** et **SWR** automatisent tout cela : elles gèrent le cache, les erreurs, le
rechargement, et la synchronisation en arrière-plan.

> “Là où `fetch` fait des allers-retours, React Query orchestre un trafic aérien.”

### Objectifs pédagogiques

- Comprendre la différence entre **state client** et **state serveur**.
- Utiliser React Query (`useQuery`, `useMutation`) pour le cycle de données complet.
- Découvrir SWR et sa logique *stale-while-revalidate*.
- Implémenter un tableau de bord dynamique, synchronisé avec une API réelle.

---

## 3.2 React Query : l’état du serveur maîtrisé

React Query (TanStack Query) repose sur une idée simple :  
les données venant du serveur ne devraient pas être stockées dans le state local, mais dans un **cache spécialisé**.

### Exemple : afficher une liste d’utilisateurs

```jsx
import {useQuery} from "@tanstack/react-query";

function UserList() {
    const {data, isLoading, isError, refetch} = useQuery({
        queryKey: ["users"],
        queryFn: () =>
            fetch("https://jsonplaceholder.typicode.com/users").then((res) =>
                res.json()
            ),
    });

    if (isLoading) return <p>Chargement...</p>;
    if (isError) return <p>Erreur de chargement.</p>;

    return (
        <div>
            <button onClick={() => refetch()}>🔄 Rafraîchir</button>
            <ul>
                {data.map((u) => (
                    <li key={u.id}>{u.name}</li>
                ))}
            </ul>
        </div>
    );
}
```

> React Query s’occupe du **cache, du rechargement automatique** et de la **gestion des erreurs**,  
> sans écrire une seule ligne de `useEffect` ou `useState`.

---

## 3.3 Mutations et mise à jour des données

Outre la récupération, React Query permet d’envoyer des données avec `useMutation()` :  
création, suppression, modification d’éléments côté serveur.

### Exemple : ajouter un utilisateur

```jsx
import {useMutation, useQueryClient} from "@tanstack/react-query";

function AddUser() {
    const queryClient = useQueryClient();

    const mutation = useMutation({
        mutationFn: (newUser) =>
            fetch("https://jsonplaceholder.typicode.com/users", {
                method: "POST",
                headers: {"Content-Type": "application/json"},
                body: JSON.stringify(newUser),
            }),
        onSuccess: () => queryClient.invalidateQueries(["users"]),
    });

    return (
        <button
            onClick={() => mutation.mutate({name: "Nouveau profil"})}
            disabled={mutation.isPending}
        >
            Ajouter un utilisateur
        </button>
    );
}
```

> La mutation envoie la donnée au serveur, puis **rafraîchit automatiquement la liste** sans recharger la page.

---

## 3.4 SWR : le cache réactif façon Vercel

**SWR** (pour *stale-while-revalidate*) part du principe suivant :  
afficher **tout de suite la dernière donnée en cache**, puis la **rafraîchir en arrière-plan**.

### Exemple avec SWR

```jsx
import useSWR from "swr";

const fetcher = (url) => fetch(url).then((res) => res.json());

function ProductList() {
    const {data, error, isLoading} = useSWR(
        "https://fakestoreapi.com/products",
        fetcher
    );

    if (isLoading) return <p>Chargement...</p>;
    if (error) return <p>Erreur : {error.message}</p>;

    return (
        <ul>
            {data.slice(0, 5).map((p) => (
                <li key={p.id}>{p.title}</li>
            ))}
        </ul>
    );
}
```

> L’utilisateur voit **immédiatement** des données, même sans connexion,  
> puis l’application les met à jour dès que possible.

---

## 3.5 Quand utiliser ces bibliothèques ?

| Besoin                                | Outil recommandé  | Avantage principal                           |
|---------------------------------------|-------------------|----------------------------------------------|
| Appels ponctuels, peu de logique      | `fetch` / `axios` | Simplicité et contrôle manuel                |
| Application connectée, cache, refetch | **React Query**   | Gestion complète du cycle de vie des données |
| UX réactive et cache local rapide     | **SWR**           | Expérience fluide, sans blocage              |

> React Query et SWR font partie du mouvement “**server state management**” :  
> l’idée que les données distantes méritent leur propre logique, distincte du state client.

---

## Mise en pratique

### Objectif

Créer un **tableau de bord d’utilisateurs** :

- Utiliser React Query pour récupérer et afficher la liste.
- Ajouter une mutation pour créer un nouvel utilisateur.
- Ajouter un bouton pour recharger la liste sans rechargement complet.

> **Challenge bonus :** utiliser SWR pour afficher des “produits récents” en cache tout en rafraîchissant
> automatiquement les données.

---

## En résumé

| Principe clé            | Effet direct                                    | Valeur apportée                 |
|-------------------------|-------------------------------------------------|---------------------------------|
| React Query             | Gestion automatique du cache et du rechargement | Réduction du code répétitif     |
| SWR                     | Affichage instantané + revalidation en fond     | Expérience fluide et réactive   |
| Server State Management | Séparation claire des données distantes         | Meilleure performance et clarté |

> **À retenir :** ces outils ne remplacent pas `fetch`, ils remplacent la répétition.  
> Ils permettent à l’application de respirer et au développeur de dormir.
