# Partie 4 — Cycle de vie et hooks de base

## 4.1 Le cycle de vie du composant

Chaque composant React vit selon un cycle :  
il **naît**, **se met à jour**, puis **disparaît**.  
Comprendre ce cycle, c’est savoir **quand et pourquoi** le code s’exécute.

Avant l’arrivée des hooks, ce cycle était géré par les méthodes de classe (`componentDidMount`, `componentDidUpdate`,
`componentWillUnmount`).  
Aujourd’hui, il repose sur les **hooks fonctionnels**, principalement `useState` et `useEffect`.

> Un hook, c’est une fonction spéciale qui relie le composant aux mécanismes internes de React.

---

## 4.2 `useEffect` : gérer les effets de bord

Un **effet de bord** est une action qui sort du simple rendu :  
appel à une API, mise à jour du titre de la page, écoute d’événement, etc.  
Le hook `useEffect` permet de les exécuter proprement.

```jsx
import {useState, useEffect} from "react";

function Clock() {
    const [time, setTime] = useState(new Date());

    useEffect(() => {
        const timer = setInterval(() => setTime(new Date()), 1000);
        return () => clearInterval(timer); // nettoyage à la fin du cycle
    }, []); // tableau vide = exécution une seule fois au montage

    return <p>Il est {time.toLocaleTimeString()}.</p>;
}
```

Dans cet exemple :

- Le composant crée un intervalle quand il est monté.
- L’effet renvoie une fonction de nettoyage, exécutée au démontage.
- Le tableau de dépendances `[]` indique à React de n’exécuter l’effet qu’une fois.

| Dépendances  | Moment d’exécution                          |
|--------------|---------------------------------------------|
| `[]`         | Une seule fois (au montage)                 |
| `[variable]` | À chaque changement de la variable indiquée |
| *Absente*    | Après chaque rendu (peu performant)         |

> **Règle d’or :** chaque effet doit avoir une raison d’exister et un nettoyage clair.

---

## 4.3 Lien entre `useState` et `useEffect`

`useState` gère les **données internes**,  
`useEffect` réagit à leurs **changements dans le temps**.  
Ensemble, ils reproduisent la logique de vie d’un composant.

```jsx
function FetchUser() {
    const [user, setUser] = useState(null);

    useEffect(() => {
        fetch("https://jsonplaceholder.typicode.com/users/1")
            .then((res) => res.json())
            .then((data) => setUser(data));
    }, []); // exécution au montage

    if (!user) return <p>Chargement...</p>;
    return <p>Bienvenue, {user.name} !</p>;
}
```

> Les hooks permettent d’écrire un code à la fois **asynchrone, lisible et prévisible**.  
> Plus besoin de classes : tout se joue dans la fonction.

---

## 4.4 Les bonnes pratiques des hooks

1. Toujours appeler les hooks **au début** du composant (jamais dans une condition).
2. Ne jamais les utiliser **en dehors d’un composant React**.
3. Isoler les effets par rôle : un effet pour une tâche spécifique.
4. Documenter les dépendances dans le tableau `[]`.

> Les hooks simplifient la logique, mais exigent une rigueur d’écriture.

---

## Exercice de mise en pratique

Créez un composant `RandomQuote` qui :

1. Appelle une API publique pour afficher une citation aléatoire.
2. Affiche “Chargement…” en attendant la réponse.
3. Rafraîchit la citation automatiquement toutes les 10 secondes.

> Bonus : ajoutez un bouton “Nouvelle citation” pour forcer le rafraîchissement.

---

## En résumé

Le couple `useState` / `useEffect` donne vie aux composants React :  
ils rendent possible la **réactivité dans le temps**.

| Hook             | Rôle principal                       | Analogie ancienne              |
|------------------|--------------------------------------|--------------------------------|
| `useState`       | Gérer les données internes           | `this.state` / `setState()`    |
| `useEffect`      | Réagir aux changements et événements | `componentDidMount` / `Update` |
| `return` (effet) | Nettoyer les effets avant démontage  | `componentWillUnmount`         |

> Les hooks ne sont pas de la “magie React” : ce sont les fondations modernes du cycle de vie fonctionnel.  
> Ils transforment une simple fonction en **composant vivant**.
