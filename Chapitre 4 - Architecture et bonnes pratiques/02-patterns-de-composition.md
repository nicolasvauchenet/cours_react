# Partie 2 — Patterns de composition

## 2.1 Le principe de composition

React repose sur un concept fondateur : **la composition**.  
Au lieu d’hériter ou de modifier un comportement existant, on assemble des composants pour créer une interface
complète.  
Chaque pièce reste indépendante, testable et remplaçable.

> “En React, on ne hérite pas — on compose.”

La composition consiste à **imbriquer des composants** pour créer un tout cohérent.  
C’est la raison pour laquelle React est parfois comparé à un jeu de LEGO :  
chaque brique est autonome, mais l’ensemble prend sens une fois assemblé.

### Exemple simple

```jsx
function Card({title, children}) {
    return (
        <div className="card">
            <h3>{title}</h3>
            <div>{children}</div>
        </div>
    );
}

function App() {
    return (
        <Card title="Bienvenue">
            <p>Voici une carte composée avec React.</p>
        </Card>
    );
}
```

> Ici, `Card` ne sait rien de son contenu : il l’accueille.  
> Le pattern `children` est le cœur de la composition React.

---

## 2.2 Atomic Design : la biologie du front-end

Conçu par **Brad Frost**, le modèle d’**Atomic Design** propose une hiérarchie naturelle de composants.  
Il permet de concevoir des interfaces cohérentes, réutilisables et scalables.

| Niveau       | Exemple React              | Description                           |
|--------------|----------------------------|---------------------------------------|
| **Atom**     | Button, Input              | Élément basique et isolé              |
| **Molecule** | SearchBar (Input + Button) | Ensemble cohérent de plusieurs atomes |
| **Organism** | Header, CardList           | Bloc fonctionnel complet              |
| **Template** | PageLayout                 | Structure globale sans contenu réel   |
| **Page**     | HomePage, ProfilePage      | Vue concrète et routée                |

> L’Atomic Design donne un cadre mental : chaque composant a une échelle, un rôle et une portée.

### Exemple d’application concrète

```text
src/
 ├── ui/
 │   ├── atoms/
 │   ├── molecules/
 │   ├── organisms/
 │   ├── templates/
 │   └── pages/
```

> On passe d’un chaos de composants à un **écosystème hiérarchisé**.

---

## 2.3 Patterns avancés de composition

### Pattern “Container / Presentational”

- **Composant de présentation** : se concentre sur l’affichage (stateless).
- **Composant conteneur** : gère la logique, les données et le state.

```jsx
// Presentational
function UserList({users}) {
    return (
        <ul>
            {users.map((u) => (
                <li key={u.id}>{u.name}</li>
            ))}
        </ul>
    );
}

// Container
function UserListContainer() {
    const [users, setUsers] = useState([]);

    useEffect(() => {
        fetch("/api/users").then((res) => res.json()).then(setUsers);
    }, []);

    return <UserList users={users}/>;
}
```

> Ce pattern favorise la **séparation des responsabilités** et la réutilisabilité des vues.

---

### Pattern “Render Props”

Ce pattern consiste à **passer une fonction** à un composant, qui la **rendra** à l’intérieur de son propre rendu.  
Idéal pour partager la logique sans modifier la hiérarchie.

```jsx
function DataProvider({children}) {
    const [data, setData] = useState(null);
    useEffect(() => {
        fetch("/api/data").then((r) => r.json()).then(setData);
    }, []);
    return children(data);
}

<DataProvider>
    {(data) => data ? <Display data={data}/> : <p>Chargement...</p>}
</DataProvider>
```

> Pattern puissant mais souvent remplacé aujourd’hui par les **hooks personnalisés**.

---

## 2.4 Patterns modernes : hooks et composition fonctionnelle

Les **hooks personnalisés** sont aujourd’hui le pattern dominant pour partager la logique.

```jsx
function useUsers() {
    const [users, setUsers] = useState([]);
    useEffect(() => {
        fetch("/api/users").then((r) => r.json()).then(setUsers);
    }, []);
    return users;
}

function UserList() {
    const users = useUsers();
    return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

> Ce pattern remplace avantageusement les HOC et Render Props :  
> la logique reste réutilisable **sans changer la structure du JSX**.

---

## Exercice de mise en pratique

1. Identifiez un composant complexe dans votre projet.
2. Décomposez-le selon la logique Atomic Design.
3. Créez au moins un **container**, un **composant de présentation** et un **hook personnalisé**.
4. Documentez la hiérarchie dans un fichier `COMPOSITION.md`.

> Bonus : illustrez ton découpage avec un diagramme Mermaid.

---

## En résumé

La composition est la **clé de voûte** de React.  
Elle remplace l’héritage par une logique de **collaboration entre composants**.

| Principe clé           | Effet direct                            |
|------------------------|-----------------------------------------|
| **Isolation**          | Chaque composant fait une seule chose   |
| **Réutilisation**      | Les briques peuvent se combiner partout |
| **Cohérence visuelle** | L’interface garde une unité             |
| **Scalabilité**        | Le code grandit sans s’effondrer        |

> “Composer, c’est construire un langage commun entre le code et le design.”
