# Partie 1 — Comprendre JSX : le langage visuel de React

## 1.1 Qu’est-ce que le JSX ?

JSX est la **syntaxe expressive** qui permet de mélanger le JavaScript et la structure d’interface.  
Plutôt que d’écrire du HTML et du JS dans deux mondes séparés, JSX les fusionne pour décrire
**ce que doit afficher le composant**.

Avant, il fallait écrire du code impératif :

```javascript
const title = document.createElement("h1");
title.textContent = "Bonjour React";
document.body.appendChild(title);
```

Avec JSX, on écrit directement :

```javascript
function App() {
    return <h1>Bonjour React</h1>;
}
```

> JSX n’est pas du HTML : c’est une **extension de syntaxe JavaScript** qui produit des appels à
`React.createElement()`.

---

## 1.2 Les règles fondamentales du JSX

JSX est strict : il impose des conventions qui garantissent la cohérence du rendu.

1. **Un seul élément parent** doit envelopper le contenu.  
   Si besoin, on utilise un fragment vide : `<> ... </>`.
2. Les **expressions JavaScript** s’écrivent entre accolades `{}`.  
   Exemple : `{user.name}` ou `{items.length}`.
3. Les **attributs** suivent la convention camelCase : `className`, `onClick`, `htmlFor`.

```jsx
function Welcome(props) {
    return (
        <>
            <h1 className="title">Salut, {props.name} !</h1>
            <button onClick={() => alert("Clic !")}>Clique-moi</button>
        </>
    );
}
```

> En JSX, tout est expression : même le HTML devient du JavaScript.

---

## 1.3 Avantages de JSX

| Avantage                  | Description                                                 |
|---------------------------|-------------------------------------------------------------|
| **Lisibilité**            | Le code exprime directement le rendu attendu.               |
| **Cohérence**             | Logique et interface dans un même fichier.                  |
| **Productivité**          | Moins de context switching entre JS et HTML.                |
| **Erreurs détectées tôt** | Le compilateur Babel vérifie la validité syntaxique du JSX. |

> JSX rend le code **déclaratif** : on décrit l’état final, pas la suite d’actions pour y arriver.

---

## Exercice de mise en pratique

Créez un composant `Greeting` qui :

1. Accepte une prop `name`.
2. Affiche “Bonjour, [name] !” dans un `<h2>`.
3. Contient un paragraphe indiquant la date du jour (calculée en JS).

> Bonus : affichez une couleur de texte différente selon que le jour est pair ou impair.

---

## En résumé

JSX est la **porte d’entrée** vers la logique déclarative de React.  
Il permet d’écrire du code qui **ressemble à du HTML** tout en conservant la **puissance du JavaScript**.

- Le JSX relie la logique et la vue.
- Chaque expression est une donnée vivante.
- Le code devient une description claire de l’interface.

> JSX n’est pas une syntaxe cosmétique : c’est le langage naturel de la réactivité.
