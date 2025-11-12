# Partie 4 — Structurer la communication dans une application

## 4.1 Séparer les responsabilités

Dans une application sérieuse, les appels d’API ne doivent **jamais** être dispersés dans les composants.  
Chaque composant doit se concentrer sur l’affichage, pas sur la logique réseau.  
Les requêtes HTTP, les URL et les transformations de données doivent être **centralisées** dans un dossier `services/`.

> “Un composant qui parle directement au serveur, c’est comme un acteur qui improvise son texte : ça finit toujours
> mal.”

### Objectifs pédagogiques

- Comprendre pourquoi séparer **UI** et **logique réseau**.
- Créer des services réutilisables et testables.
- Gérer les variables d’environnement et la sécurité.

---

## 4.2 Créer un service d’API centralisé

L’idée : regrouper toutes les requêtes dans des fichiers dédiés.  
Cela simplifie la maintenance et évite la duplication de logique (`fetch`, gestion d’erreur, parsing JSON...).

### Exemple : `UserService.js`

```jsx
// src/services/UserService.js
import axios from "axios";

const API_URL = "https://jsonplaceholder.typicode.com/users";

export const UserService = {
    getAll: async () => {
        const response = await axios.get(API_URL);
        return response.data;
    },
    getOne: async (id) => {
        const response = await axios.get(`${API_URL}/${id}`);
        return response.data;
    },
    create: async (user) => {
        const response = await axios.post(API_URL, user);
        return response.data;
    },
};
```

> Tous les composants utilisent ce service : s’il faut changer l’URL, un seul fichier à modifier.

---

## 4.3 Utiliser un service dans un composant React

```jsx
import {useEffect, useState} from "react";
import {UserService} from "../services/UserService";

export function UserDashboard() {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        UserService.getAll().then(setUsers);
    }, []);

    return (
        <div>
            <h2>Utilisateurs</h2>
            <ul>
                {users.map((u) => (
                    <li key={u.id}>{u.name}</li>
                ))}
            </ul>
        </div>
    );
}
```

> Les composants deviennent plus clairs : ils affichent les données, sans se soucier d’où elles viennent.

---

## 4.4 Variables d’environnement et sécurité

Ne jamais coder une clé API ou une URL confidentielle en dur dans le code.  
React permet d’utiliser un fichier `.env` pour stocker ces valeurs en sécurité.

### Exemple d’utilisation

```console
# .env
REACT_APP_API_URL=https://api.monapp.com
REACT_APP_API_KEY=abcdef123456
```

```jsx
const API_URL = process.env.REACT_APP_API_URL;
const API_KEY = process.env.REACT_APP_API_KEY;

fetch(`${API_URL}/users?key=${API_KEY}`);
```

> Ces variables ne doivent **jamais** être versionnées (ajoutez `.env` dans votre `.gitignore`).

---

## 4.5 Bonnes pratiques de communication

- **Mutualiser** les appels dans des services réutilisables.
- **Gérer les erreurs globalement** (intercepteurs Axios, alertes contextuelles, etc.).
- **Limiter les appels simultanés** : utiliser le cache et la pagination.
- **Isoler la configuration** (URL, tokens, headers).
- **Documenter** les endpoints utilisés (Swagger, Postman…).

> Une API bien intégrée est comme un contrat clair : chacun sait ce qu’il doit dire et entendre.

---

## Mise en pratique

### Objectif

Créer un dossier `services/` avec deux fichiers :

- `UserService.js` : gère les utilisateurs.
- `PostService.js` : gère les articles.

Puis construire un tableau de bord qui affiche les deux listes grâce à ces services.  
Ajoutez un champ `.env` pour gérer l’URL d’API.

> **Challenge bonus :** ajouter une gestion d’erreur globale avec un `ErrorBoundary` ou un contexte dédié.

---

## En résumé

| Principe clé              | Effet direct                          | Valeur apportée         |
|---------------------------|---------------------------------------|-------------------------|
| Dossier `services/`       | Centralisation des appels d’API       | Maintenance simplifiée  |
| Variables d’environnement | Configuration externe sécurisée       | Flexibilité et sécurité |
| Responsabilités séparées  | Composants plus lisibles et testables | Code propre et scalable |

> **À retenir :** une communication claire passe aussi par un code organisé — entre le frontend et le backend, comme
> entre les développeurs eux-mêmes.
