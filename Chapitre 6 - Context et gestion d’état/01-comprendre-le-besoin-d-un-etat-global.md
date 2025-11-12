# Partie 1 — Comprendre le besoin d’un état global

## 1.1 Pourquoi partager l’état ?

Quand une application React grandit, certains composants ont besoin de **données communes** :  
l’utilisateur connecté, le thème du site, le panier, la langue d’affichage, etc.  
Transmettre ces données de parent en enfant à travers toute la hiérarchie devient vite un cauchemar.  
C’est le **prop drilling** : les props traversent des composants qui n’en ont même pas besoin.

> “Passer des props à chaque étage, c’est comme hurler d’un étage à l’autre pour se demander l’heure.”

### Objectifs pédagogiques

- Identifier les limites du passage de props.
- Comprendre la différence entre état local et état global.
- Poser les bases d’une architecture de données cohérente.

---

## 1.2 Définition et principes

**État local (useState)**  
Les données sont stockées et gérées par un seul composant.

**État global**  
Les données sont partagées entre plusieurs composants via un mécanisme centralisé.

L’état global est souvent la **source de vérité** de l’application :  
c’est là que résident les informations durables et cohérentes entre les vues.

```jsx
function App() {
    const [theme, setTheme] = useState("light");
    return (
        <div>
            <Header theme={theme}/>
            <Main theme={theme}/>
        </div>
    );
}
```

> Ici, `theme` doit être passé manuellement à chaque composant.  
> Si dix sous-composants ont besoin du thème, cela devient ingérable.

---

## 1.3 Exemple d’un besoin d’état global

Prenons un cas concret : un site e-commerce.  
Le panier (`cart`) est visible depuis plusieurs pages : accueil, produit, paiement, confirmation.  
Chaque ajout doit mettre à jour le panier **partout**.

### Approche naïve : props et callbacks

```jsx
function Product({addToCart}) {
    return <button onClick={() => addToCart("Chaise en chêne")}>Ajouter</button>;
}

function App() {
    const [cart, setCart] = useState([]);
    const addToCart = (item) => setCart([...cart, item]);

    return (
        <>
            <Header cart={cart}/>
            <Product addToCart={addToCart}/>
        </>
    );
}
```

Cette approche fonctionne… tant que l’application reste petite.  
Mais quand le panier doit être consulté dans plusieurs pages, ou partagé entre plusieurs composants profonds,  
le passage de props devient un vrai **brouillard de dépendances**.

---

## Mise en pratique

### Objectif

Créer une petite application React avec deux composants :

- Un composant `Header` affichant un compteur d’articles.
- Un composant `ProductList` ajoutant des produits au panier.

Le but : observer la difficulté de synchroniser le panier entre les deux sans contexte global.

> **Question de réflexion :**  
> Si trois composants éloignés ont besoin du même état, comment les connecter sans tout propager ?

---

## En résumé

| Principe clé           | Effet direct                                | Valeur apportée              |
|------------------------|---------------------------------------------|------------------------------|
| État local isolé       | Simple à gérer dans un petit composant      | Facilité de débogage         |
| État global centralisé | Partagé par tout l’arbre de composants      | Cohérence et synchronisation |
| Prop drilling excessif | Complexité, couplage fort, maintenance dure | Nécessité du Context API     |

> **À retenir :** l’état global n’est pas un luxe, c’est une nécessité dès que les données dépassent les frontières d’un
> seul composant.
