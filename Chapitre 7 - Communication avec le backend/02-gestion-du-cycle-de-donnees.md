# Partie 2 — Gestion du cycle de données dans React

## 2.1 Les trois états d’une requête

Quand une application React interagit avec une API, elle traverse toujours **trois étapes** :

1. **Chargement** : la requête est en cours.
2. **Succès** : les données sont reçues et affichées.
3. **Erreur** : le serveur n’a pas répondu ou a renvoyé un problème.

Ignorer ces étapes rend une application **incompréhensible** pour l’utilisateur :  
il ne sait pas si elle travaille, si elle a échoué, ou si elle a fini.

> “Le silence d’une application, c’est le bruit du désintérêt.”

### Objectifs pédagogiques

- Gérer les états `loading`, `error` et `data` dans un composant.
- Afficher un rendu conditionnel selon le statut de la requête.
- Préparer le terrain pour une gestion plus avancée avec React Query.

---

## 2.2 Exemple : affichage conditionnel des états

```jsx
import {useEffect, useState} from "react";

function UserList() {
    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        fetch("https://jsonplaceholder.typicode.com/users")
            .then((res) => {
                if (!res.ok) throw new Error("Erreur serveur !");
                return res.json();
            })
            .then((data) => setUsers(data))
            .catch((err) => setError(err.message))
            .finally(() => setLoading(false));
    }, []);

    if (loading) return <p>Chargement...</p>;
    if (error) return <p>Erreur : {error}</p>;

    return (
        <ul>
            {users.map((u) => (
                <li key={u.id}>{u.name}</li>
            ))}
        </ul>
    );
}
```

> Ce schéma simple couvre 90 % des cas d’utilisation réels : il garde l’interface cohérente, même en cas d’échec réseau.

---

## 2.3 Rafraîchir et mettre à jour les données

Les données reçues d’une API peuvent devenir obsolètes.  
On peut forcer leur mise à jour à l’aide d’un **refetch** manuel ou automatique.

### Exemple : bouton de rafraîchissement

```jsx
function RefreshableUserList() {
    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(false);

    const fetchUsers = async () => {
        setLoading(true);
        const res = await fetch("https://jsonplaceholder.typicode.com/users");
        const data = await res.json();
        setUsers(data);
        setLoading(false);
    };

    useEffect(() => {
        fetchUsers();
    }, []);

    return (
        <div>
            <button onClick={fetchUsers}>🔄 Rafraîchir</button>
            {loading ? (
                <p>Chargement...</p>
            ) : (
                <ul>
                    {users.map((u) => (
                        <li key={u.id}>{u.name}</li>
                    ))}
                </ul>
            )}
        </div>
    );
}
```

> Le rechargement manuel est une première étape vers la **synchronisation en temps réel**,  
> qui sera gérée plus efficacement avec React Query ou SWR.

---

## 2.4 Gérer les erreurs réseau proprement

Le réseau est capricieux : il faut toujours prévoir l’échec.  
Afficher un message clair permet d’éviter la frustration utilisateur.

### Exemple de gestion d’erreur utilisateur

```javascript
if (error) {
    return (
        <div>
            <p>Impossible de récupérer les données 😢</p>
            <button onClick={fetchUsers}>Réessayer</button>
        </div>
    );
}
```

> L’application ne doit jamais “planter” silencieusement.  
> Une bonne UX, c’est aussi une gestion d’erreur bienveillante.

---

## Mise en pratique

### Objectif

Créer une mini-application `WeatherApp` :

- Récupérer la météo d’une ville via une API publique (ex : OpenWeatherMap).
- Afficher un indicateur de chargement, un message d’erreur et les données.
- Ajouter un bouton “Recharger”.

> **Challenge bonus :** afficher la date de la dernière mise à jour.

---

## En résumé

| Principe clé                | Effet direct                         | Valeur apportée                |
|-----------------------------|--------------------------------------|--------------------------------|
| Gestion du cycle de requête | Interface réactive et compréhensible | Feedback utilisateur clair     |
| État `loading`              | Visualisation du travail en cours    | Patience et confiance          |
| État `error`                | Communication en cas d’échec         | Résilience et transparence     |
| Rafraîchissement manuel     | Données toujours à jour              | Contrôle de la synchronisation |

> **À retenir :** maîtriser le cycle de données, c’est apprendre à donner du rythme et de la fiabilité à votre
> interface.
