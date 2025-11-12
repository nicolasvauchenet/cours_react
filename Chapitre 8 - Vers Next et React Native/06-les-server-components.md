# Fiche complémentaire — Les Server Components dans React et Next.js

Les **Server Components** (RSC) sont une révolution discrète mais profonde dans l’écosystème React.  
Ils permettent à React de **rendre une partie du composant côté serveur**, avant même d’arriver dans le navigateur.

> “Les Server Components, c’est un peu comme si React respirait avant de parler.”

---

## 1. Contexte et raison d’être

Historiquement, React rend tout **côté client (CSR)** :  
le navigateur télécharge le JavaScript, exécute les composants, et affiche le résultat.  
Mais cela pose deux limites :

- Des bundles JavaScript de plus en plus lourds.
- Des données qui nécessitent toujours un appel d’API après le rendu initial.

Les **Server Components** corrigent cela :  
React peut maintenant **exécuter certains composants directement sur le serveur**,  
générer leur contenu en HTML, puis envoyer ce résultat au client.  
Le navigateur n’a plus besoin d’exécuter leur code JavaScript.

---

## 2. Principe de fonctionnement

Les Server Components sont **rendus sur le serveur**, puis **transmis au client** sous forme de flux.  
Ils peuvent cohabiter avec des **Client Components**, qui eux restent interactifs dans le navigateur.

### Schéma simplifié

```console
[Serveur React] --(rend les composants)--> [Navigateur] --(hydrate les interactifs)-->
```

Le résultat :

- Moins de JavaScript à télécharger.
- Accès direct à la base de données ou aux API côté serveur.
- Rendu plus rapide et plus sûr.

---

## 3. Exemple concret avec Next.js 13+

Depuis la version 13, **Next.js** active les Server Components par défaut dans le dossier `app/`.

### Exemple simple

```javascript
// app/page.js (Server Component)
import UserList from "./UserList";

export default function Home() {
    return (
        <main>
            <h1>Utilisateurs</h1>
            <UserList/>
        </main>
    );
}

// app/UserList.js (Server Component)
export default async function UserList() {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    const users = await res.json();

    return (
        <ul>
            {users.map((u) => (
                <li key={u.id}>{u.name}</li>
            ))}
        </ul>
    );
}
```

> Ici, `UserList` est rendu **intégralement côté serveur** :  
> le navigateur reçoit déjà le HTML final, sans avoir à exécuter la requête fetch.

---

## 4. Server vs Client Components

| Type de composant    | Où il s’exécute | Peut utiliser `useState` / `useEffect` ? | Accès aux données serveur  | Idéal pour...                       |
|----------------------|-----------------|------------------------------------------|----------------------------|-------------------------------------|
| **Server Component** | Serveur         | ❌ Non                                    | ✅ Oui                      | Rendu de données, contenu statique  |
| **Client Component** | Navigateur      | ✅ Oui                                    | ❌ Non (sauf via fetch API) | Interaction, formulaires, animation |

> Les Server Components s’occupent du contenu, les Client Components de l’expérience.

---

## 5. Avantages clés

- **Performance** : moins de JavaScript à charger côté client.
- **Sécurité** : les appels à la base de données restent côté serveur.
- **SEO** : contenu directement présent dans le HTML.
- **Simplicité** : pas besoin d’API intermédiaire pour chaque donnée.
- **Interopérabilité** : possibilité de combiner Server et Client Components dans une même arborescence.

---

## 6. Exemple mixte

### Exemple : composant serveur + composant interactif

```javascript
// app/page.js
import ProductList from "./ProductList";
import CartButton from "./CartButton";

export default function Page() {
    return (
        <div>
            <ProductList/>
            {/* Server Component */}
            <CartButton/>
            {/* Client Component */}
        </div>
    );
}

// app/ProductList.js
export default async function ProductList() {
    const res = await fetch("https://fakestoreapi.com/products");
    const products = await res.json();
    return (
        <ul>
            {products.map((p) => (
                <li key={p.id}>{p.title}</li>
            ))}
        </ul>
    );
}

// app/CartButton.js
"use client";
import {useState} from "react";

export default function CartButton() {
    const [count, setCount] = useState(0);
    return <button onClick={() => setCount(count + 1)}>Panier ({count})</button>;
}
```

> Le composant serveur affiche les produits.  
> Le composant client gère les interactions.  
> Les deux vivent dans la même page, sans duplication de logique.

---

## 7. Points d’attention

- Impossible d’utiliser les Hooks d’état ou d’effet (`useState`, `useEffect`) dans un Server Component.
- Un composant client doit être explicitement déclaré avec `"use client"`.
- Les Server Components nécessitent **Node.js** côté serveur (ou un environnement équivalent).
- Certaines bibliothèques tierces (UI, charts, etc.) ne sont pas encore compatibles.

---

## En résumé

| Principe clé                 | Effet direct                       | Valeur ajoutée       |
|------------------------------|------------------------------------|----------------------|
| Rendu côté serveur           | Moins de JS, plus de vitesse       | Performance          |
| Pas de Hooks React           | Code plus pur, plus prévisible     | Stabilité            |
| Accès direct aux données     | Suppression des API intermédiaires | Simplicité           |
| Coexistence client / serveur | Flexibilité totale                 | Architecture moderne |

> **À retenir :** Les Server Components redéfinissent la frontière entre frontend et backend.  
> Ils transforment React en un langage universel du rendu, capable d’habiter à la fois le serveur et le navigateur.
