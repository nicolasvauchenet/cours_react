# Partie 2 — Routes imbriquées et hiérarchie des vues

## 2.1 Comprendre la structure imbriquée

Une application React n’est pas qu’une suite de pages indépendantes.  
Souvent, certaines sections partagent une même structure visuelle : un menu, un header, un footer, etc.  
Les **routes imbriquées** permettent de **réutiliser ces layouts communs** tout en changeant le contenu interne selon la
sous-page.

> “Une route imbriquée, c’est une pièce dans une maison déjà construite.”

### Objectifs pédagogiques

- Comprendre la notion de **hiérarchie de routes**.
- Mettre en place un layout commun pour plusieurs sous-pages.
- Utiliser le composant `<Outlet />` pour afficher les vues enfants.

---

## 2.2 Définition et principes

Les routes imbriquées permettent de créer une structure logique :  
une route “parent” définit le cadre général, et ses routes “enfants” remplissent la partie centrale.

### Exemple simple de layout avec routes imbriquées

```jsx
import {BrowserRouter, Routes, Route, Outlet, Link} from "react-router-dom";

function DashboardLayout() {
    return (
        <div>
            <h1>Tableau de bord</h1>
            <nav>
                <Link to="profile">Profil</Link>
                <Link to="settings">Paramètres</Link>
            </nav>
            <Outlet/> {/* Affiche la sous-route */}
        </div>
    );
}

function Profile() {
    return <h2>Page de profil</h2>;
}

function Settings() {
    return <h2>Page de paramètres</h2>;
}

export default function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/dashboard" element={<DashboardLayout/>}>
                    <Route path="profile" element={<Profile/>}/>
                    <Route path="settings" element={<Settings/>}/>
                </Route>
            </Routes>
        </BrowserRouter>
    );
}
```

> Ici, le composant `<DashboardLayout />` définit le **cadre principal**.  
> Les sous-routes `/dashboard/profile` et `/dashboard/settings` ne remplacent pas toute la page :  
> elles s’affichent à l’intérieur de `<Outlet />`.

---

## 2.3 Pourquoi imbriquer les routes ?

Sans structure imbriquée, vous seriez obligé de **répéter** votre layout (header, navigation, footer) dans chaque
page.  
L’imbrication permet de mutualiser ce cadre, tout en gardant des composants spécialisés pour chaque sous-section.

### Avantages concrets

| Problème rencontré sans imbrication | Solution apportée par `<Outlet />`              |
|-------------------------------------|-------------------------------------------------|
| Répétition du code de layout        | Layout unique partagé par les sous-pages        |
| Navigation saccadée                 | Transition fluide à l’intérieur d’un même cadre |
| Difficulté à structurer le code     | Arborescence claire et modulaire                |

> Le routing imbriqué n’est pas qu’une question de navigation : c’est un **pattern architectural**.

---

## Exercice de mise en pratique

Créez une structure de type “espace membre” :

- `/account` : layout principal avec menu latéral
- `/account/profile` : informations du profil
- `/account/orders` : historique des commandes

Testez la navigation entre ces sous-pages : le menu reste fixe, seul le contenu change.

---

## En résumé

| Principe clé      | Effet direct                       | Valeur apportée                |
|-------------------|------------------------------------|--------------------------------|
| Routes imbriquées | Structure hiérarchique claire      | Navigation fluide et lisible   |
| `<Outlet />`      | Affichage dynamique des sous-pages | Réutilisation du layout parent |
| Layout partagé    | Moins de duplication dans le code  | Maintenance simplifiée         |

> **À retenir :** les routes imbriquées font du routing une véritable **architecture de vues**,  
> pas seulement un système de liens.
