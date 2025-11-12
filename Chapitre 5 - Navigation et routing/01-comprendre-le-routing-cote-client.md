# Partie 1 — Comprendre le routing côté client

## 1.1 D’un site multipage à une Single Page Application

Avant React, le web fonctionnait sur un principe simple : **chaque page = une requête serveur**.  
Chaque clic rechargeait un nouveau document HTML, et les transitions étaient lentes, visibles, parfois frustrantes.

Avec les **Single Page Applications (SPA)**, le modèle change radicalement :  
l’application charge une seule fois la page principale, puis **met à jour dynamiquement** son contenu grâce à
JavaScript.  
Le navigateur ne recharge plus le document, il **change simplement de vue**.

> “Le routing côté client, c’est l’art de simuler plusieurs pages dans une seule.”

### Objectifs pédagogiques

- Comprendre le rôle du router dans une application React.
- Identifier les différences entre navigation serveur et navigation client.
- Situer le routing dans le cycle d’une SPA.

---

## 1.2 Définition et principes

Le **routing** est le mécanisme qui lie une **URL** à un **composant React**.  
C’est ce qui permet à l’utilisateur de naviguer entre les différentes parties de l’application sans recharger la page.

En React, cette logique est assurée par la bibliothèque **React Router**.  
Elle introduit plusieurs composants et hooks essentiels :

- `<BrowserRouter>` : le conteneur principal du router.
- `<Routes>` et `<Route>` : définissent la correspondance entre URL et composants.
- `<Link>` : permet de naviguer sans rafraîchir la page.
- `useNavigate()` : offre une navigation programmée depuis le code.

```jsx
import {BrowserRouter, Routes, Route, Link} from "react-router-dom";

export default function App() {
    return (
        <BrowserRouter>
            <nav>
                <Link to="/">Accueil</Link>
                <Link to="/about">À propos</Link>
            </nav>

            <Routes>
                <Route path="/" element={<Home/>}/>
                <Route path="/about" element={<About/>}/>
            </Routes>
        </BrowserRouter>
    );
}
```

> Dans une SPA, c’est **React** qui écoute les changements d’URL et affiche le bon composant,  
> sans jamais recharger la page. Le serveur n’intervient plus à chaque navigation : il ne sert qu’au premier rendu.

---

## 1.3 Navigation déclarative

L’un des avantages majeurs de React Router est sa **déclaration explicite** des routes.  
Plutôt que de coder la logique de navigation manuellement, on décrit la structure de l’application comme une carte des
chemins disponibles.

### Exemple de routes principales

```jsx
<Routes>
    <Route path="/" element={<Home/>}/>
    <Route path="/contact" element={<Contact/>}/>
    <Route path="/products/:id" element={<ProductDetail/>}/>
</Routes>
```

Ici :

- `/` affiche la page d’accueil.
- `/contact` affiche le formulaire de contact.
- `/products/:id` affiche un produit spécifique selon son identifiant.

> Cette approche rend la navigation **prévisible, testable et maintenable**.

---

## Exercice de réflexion

Créez une mini-application React avec trois pages : `Accueil`, `À propos`, `Contact`.  
Utilisez `Link` pour passer d’une page à l’autre, sans jamais recharger le navigateur.  
Observez dans la console que l’URL change, mais que la page ne se recharge pas.

> Objectif : ressentir la différence entre navigation serveur et navigation client.

---

## En résumé

| Principe clé                     | Effet direct                          | Valeur apportée                 |
|----------------------------------|---------------------------------------|---------------------------------|
| Routing côté client              | Navigation sans rechargement          | Expérience fluide et moderne    |
| Déclaration explicite des routes | Structure claire du code              | Maintenance facilitée           |
| URL liée à un composant          | Vue cohérente avec l’adresse affichée | Navigation intuitive et logique |

> **À retenir :** le routing transforme une simple application en un véritable système de navigation,  
> où chaque composant devient une destination logique.
