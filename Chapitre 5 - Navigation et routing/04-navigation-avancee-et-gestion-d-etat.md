# Partie 4 — Navigation avancée et gestion de l’état

## 4.1 Navigation programmatique et historique

Lorsque la navigation dépend de la logique métier plutôt que d’un simple clic,  
on parle de **navigation programmatique**.  
React Router fournit le hook `useNavigate()` pour permettre aux composants de déclencher un changement de page à tout
moment.

> “Naviguer depuis le code, c’est donner au programme la liberté de choisir le prochain écran.”

### Objectifs pédagogiques

- Savoir utiliser `useNavigate()` pour rediriger après une action.
- Comprendre la différence entre navigation **déclarative** (`<Link />`) et **impérative** (`navigate()`).
- Gérer les retours en arrière avec l’historique du navigateur.

---

## 4.2 Exemple de navigation impérative

```jsx
import {useNavigate} from "react-router-dom";

export default function LoginForm() {
    const navigate = useNavigate();

    const handleLogin = (event) => {
        event.preventDefault();
        // ... traitement du login
        navigate("/dashboard");
    };

    return (
        <form onSubmit={handleLogin}>
            <input type="text" placeholder="Email"/>
            <input type="password" placeholder="Mot de passe"/>
            <button type="submit">Connexion</button>
        </form>
    );
}
```

> Ici, la redirection ne dépend pas d’un lien mais d’un **événement métier** :  
> après validation du formulaire, le code décide où aller.

---

## 4.3 Synchroniser le routing avec l’état global

Dans une application complexe, le routing ne doit pas vivre isolé :  
il doit **refléter l’état global** de l’application.  
Par exemple, le router doit s’adapter si l’utilisateur change de rôle, si un mode “invité” est activé, ou si un
chargement asynchrone modifie le contexte.

### Exemple d’intégration avec le contexte global

```jsx
import {useContext} from "react";
import {useNavigate} from "react-router-dom";
import {AuthContext} from "../contexts/AuthContext";

function LogoutButton() {
    const {logout} = useContext(AuthContext);
    const navigate = useNavigate();

    const handleLogout = () => {
        logout();
        navigate("/login");
    };

    return <button onClick={handleLogout}>Se déconnecter</button>;
}
```

> Ici, le routing est **lié directement au contexte d’authentification**.  
> La navigation devient une conséquence logique d’un changement d’état global.

---

## 4.4 Navigation et feedback utilisateur

Une navigation efficace ne consiste pas seulement à “changer d’écran”,  
mais à **guider visuellement l’utilisateur** :  
indicateurs de chargement, transitions, messages de confirmation, etc.

### Bonnes pratiques

- Toujours informer lors d’une redirection automatique.
- Utiliser un indicateur visuel lors des transitions lentes.
- Conserver les informations essentielles entre les vues (via le contexte ou les paramètres d’URL).

> La navigation est aussi une **forme de communication** entre votre interface et votre utilisateur.

---

## En résumé

| Principe clé                  | Effet direct                          | Valeur apportée                   |
|-------------------------------|---------------------------------------|-----------------------------------|
| Navigation programmatique     | Redirection contrôlée par la logique  | Parcours fluide et dynamique      |
| Synchronisation avec le state | Routing aligné avec l’état global     | Application cohérente et réactive |
| Feedback utilisateur          | Meilleure perception de la navigation | Expérience fluide et maîtrisée    |

> **À retenir :** la navigation avancée fait du router un **acteur intelligent**,  
> capable de réagir à l’état global et d’orchestrer l’expérience utilisateur.
