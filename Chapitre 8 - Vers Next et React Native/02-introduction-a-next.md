# Partie 2 — Introduction à Next.js

## 2.1 Qu’est-ce que Next.js ?

**Next.js** est un framework basé sur React qui apporte une architecture complète pour les applications web modernes.  
Il combine la **simplicité de React** avec les avantages du **rendu serveur (SSR)**, de la **génération statique (SSG)**
et de la **navigation ultra-rapide**.

En d’autres termes :
> “Next.js, c’est React avec un passeport pour le serveur.”

### Objectifs pédagogiques

- Découvrir la structure et la philosophie de Next.js.
- Comprendre comment il gère les routes, les pages et les API.
- Créer une première application avec SSR et SSG.

---

## 2.2 Structure d’un projet Next.js

Next.js repose sur une organisation claire, basée sur des conventions de nommage.

### Exemple de structure de projet

```text
my-next-app/
├── pages/
│   ├── index.js
│   ├── about.js
│   └── blog/[id].js
├── components/
│   ├── Header.js
│   └── Footer.js
├── public/
│   └── logo.png
├── styles/
│   └── globals.css
└── package.json
```

- **pages/** : chaque fichier devient une route (automatiquement).
- **components/** : composants réutilisables, comme en React classique.
- **public/** : fichiers statiques accessibles depuis l’URL.
- **styles/** : gestion du CSS, modules ou Tailwind.

> “Pas de `react-router` ici : les routes vivent dans le système de fichiers.”

---

## 2.3 Les types de rendu dans Next.js

### a. Rendu côté serveur (SSR)

```javascript
export async function getServerSideProps() {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    const data = await res.json();

    return {props: {users: data}};
}

export default function Users({users}) {
    return (
        <ul>
            {users.map((u) => (
                <li key={u.id}>{u.name}</li>
            ))}
        </ul>
    );
}
```

> Cette page est **générée à chaque requête**, parfaite pour des données à jour en permanence.

---

### b. Génération statique (SSG)

```javascript
export async function getStaticProps() {
    const res = await fetch("https://jsonplaceholder.typicode.com/posts");
    const data = await res.json();

    return {props: {posts: data}, revalidate: 60};
}

export default function Blog({posts}) {
    return (
        <div>
            <h1>Derniers articles</h1>
            <ul>
                {posts.slice(0, 5).map((p) => (
                    <li key={p.id}>{p.title}</li>
                ))}
            </ul>
        </div>
    );
}
```

> Ici, la page est **générée une fois** à la build, puis régénérée toutes les 60 secondes (ISR).

---

## 2.4 Créer une API intégrée

Next.js permet aussi de créer des **API routes** directement dans le dossier `/pages/api`.

### Exemple : `/pages/api/hello.js`

```javascript
export default function handler(req, res) {
    res.status(200).json({message: "Bonjour depuis le serveur Next.js !"});
}
```

> Ces routes sont exécutées côté serveur — pas besoin d’un backend séparé pour les tests.

---

## 2.5 Navigation et liens dynamiques

Next.js remplace `react-router` par un composant intégré : `Link`.

### Exemple

```javascript
import Link from "next/link";

export default function Home() {
    return (
        <nav>
            <Link href="/about">À propos</Link>
            <Link href="/blog/1">Article #1</Link>
        </nav>
    );
}
```

> Chaque clic charge la page suivante **sans rechargement complet** — une navigation fluide et rapide.

---

## Mise en pratique

### Objectif

Créer une mini-application Next.js :

- Page d’accueil statique (`index.js`).
- Page `/users` avec données SSR.
- Page `/blog` en SSG (articles statiques).
- Route API `/api/hello`.

> **Challenge bonus :** implémenter le rechargement automatique avec ISR (toutes les 30 secondes).

---

## En résumé

| Concept clé          | Fonction                          | Bénéfice principal       |
|----------------------|-----------------------------------|--------------------------|
| `/pages`             | Génère les routes automatiquement | Simplicité               |
| `getServerSideProps` | Rendu à chaque requête            | Données toujours à jour  |
| `getStaticProps`     | Rendu à la build                  | Rapidité et cache        |
| `/api`               | Crée un backend intégré           | Autonomie et test rapide |

> **À retenir :** Next.js étend React sans le trahir — même logique, mais plus de puissance.
