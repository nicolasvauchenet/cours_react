# Partie 1 — Les fondements de la communication client-serveur

## 1.1 Comprendre le rôle du backend

Le **backend** est le cerveau invisible d’une application : il stocke, traite et fournit les données demandées par le
frontend.  
Sans lui, React ne peut afficher que des informations statiques ou locales.  
Grâce à lui, votre application devient **vivante**, alimentée par une base de données et des services dynamiques.

> “Le frontend charme, le backend raisonne.”

### Objectifs pédagogiques

- Comprendre la logique du modèle **client-serveur**.
- Identifier les différents types de requêtes HTTP (`GET`, `POST`, `PUT`, `DELETE`).
- Manipuler le format **JSON**, standard des échanges entre navigateur et serveur.

---

## 1.2 Le modèle client-serveur

Une application web repose sur un dialogue constant :  
le **client (navigateur)** envoie des requêtes, et le **serveur** renvoie des réponses.  
Ce dialogue se fait via le protocole **HTTP**, où chaque requête contient une intention.

### Exemple simplifié de dialogue

```console
> Client : GET /api/users  
< Serveur : 200 OK  
< Réponse : [{"id":1,"name":"Alice"},{"id":2,"name":"Bob"}]
```

Le navigateur (client) fait une demande (`GET`),  
le serveur la traite et renvoie une **réponse structurée** au format JSON.

---

## 1.3 Premier appel d’API avec `fetch`

`fetch()` est la méthode native du navigateur pour effectuer des requêtes HTTP asynchrones.  
Elle retourne une **promesse**, que l’on gère avec `then` et `catch`.

### Exemple : récupérer une liste d’utilisateurs

```jsx
import {useEffect, useState} from "react";

function UserList() {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        fetch("https://jsonplaceholder.typicode.com/users")
            .then((response) => response.json())
            .then((data) => setUsers(data))
            .catch((error) => console.error("Erreur :", error));
    }, []);

    return (
        <ul>
            {users.map((user) => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

> Ici, `fetch()` envoie une requête HTTP `GET`.  
> La méthode `response.json()` transforme la réponse du serveur en objet JavaScript.

---

## 1.4 Alternatives à `fetch` : Axios

**Axios** est une bibliothèque populaire qui simplifie les appels d’API et gère mieux les erreurs et les intercepteurs.

### Exemple avec Axios

```jsx
import axios from "axios";
import {useEffect, useState} from "react";

function PostList() {
    const [posts, setPosts] = useState([]);

    useEffect(() => {
        axios
            .get("https://jsonplaceholder.typicode.com/posts")
            .then((res) => setPosts(res.data))
            .catch((err) => console.error(err));
    }, []);

    return (
        <div>
            <h2>Articles</h2>
            {posts.slice(0, 5).map((p) => (
                <p key={p.id}>{p.title}</p>
            ))}
        </div>
    );
}
```

> Axios gère automatiquement la conversion JSON et offre une syntaxe plus concise.  
> Il permet aussi d’ajouter des **intercepteurs** pour gérer les tokens d’authentification ou les logs réseau.

---

## Mise en pratique

### Objectif

Créer une application React affichant une **liste de films** à partir d’une API publique
(ex : [OMDb API](https://www.omdbapi.com/)).  
Affichez le titre, l’année et l’affiche de chaque film.  
Ajoutez un bouton pour **actualiser** les données.

> **Challenge bonus :** gérer un champ de recherche et filtrer les résultats en direct.

---

## En résumé

| Principe clé      | Effet direct                          | Valeur apportée                    |
|-------------------|---------------------------------------|------------------------------------|
| Requête HTTP      | Communication entre client et serveur | Récupération de données dynamiques |
| Format JSON       | Standard d’échange de données web     | Simplicité et universalité         |
| `fetch` / `axios` | Outils pour interroger les API        | Flexibilité et compatibilité       |

> **À retenir :** maîtriser les appels d’API, c’est apprendre à faire parler votre application avec le monde extérieur.
