# Partie 2 — Virtual DOM et approche déclarative

## 2.1 Comprendre le Virtual DOM

Le **Virtual DOM** est l’une des idées les plus influentes de React.  
Pour comprendre son importance, il faut d’abord revenir à la réalité du DOM “classique” :  
chaque fois qu’un élément change, le navigateur doit recalculer le style, la position et le rendu visuel de toute la
page.  
C’est lent, surtout quand l’application devient complexe.

React introduit alors une idée élégante : **garder une copie du DOM en mémoire**,  
appelée *Virtual DOM*, et ne modifier **que les parties réellement changées**.  
Plutôt que de manipuler la page, React *décrit* le nouvel état souhaité,  
puis fait lui-même la comparaison entre l’ancien et le nouveau pour ne mettre à jour que le nécessaire.

> “Ne dis pas au navigateur ce qu’il doit faire. Dis-lui ce que tu veux obtenir, il s’en charge.”

Cette approche réduit drastiquement les erreurs et améliore la performance,  
tout en rendant le code plus lisible et plus prévisible.

### Fonctionnement simplifié

1. À chaque rendu, React crée un **Virtual DOM** (une représentation JS du DOM réel).
2. Il compare ce Virtual DOM à la version précédente grâce à un **algorithme de diff**.
3. Il applique **uniquement les changements nécessaires** dans le DOM réel.

```javascript
// Exemple simplifié de réconciliation
if (oldNode.type !== newNode.type) {
    replaceNode(oldNode, newNode);
} else {
    updateAttributes(oldNode, newNode);
    diffChildren(oldNode, newNode);
}
```

> Ce mécanisme s’appelle la **réconciliation** : React s’assure que le DOM réel reflète toujours la version la plus à
> jour du Virtual DOM.

---

## 2.2 L’approche déclarative

Avant React, le code front-end était **impératif** :  
on disait au navigateur *comment* modifier la page, étape par étape.  
Cette approche fonctionne pour des interactions simples,  
mais devient vite ingérable lorsque l’état change dans tous les sens.

React propose une approche **déclarative** :  
on décrit *ce que l’on veut voir à l’écran*, et React se charge d’en faire une réalité cohérente.

### Exemple comparatif

```javascript

// Approche impérative
const button = document.createElement('button');
button.textContent = 'Clique-moi';
button.addEventListener('click', () => {
    button.textContent = 'Cliqué !';
});
document.body.appendChild(button);
```

```javascript
// Approche déclarative avec React
function App() {
    const [clicked, setClicked] = React.useState(false);
    return (
        <button onClick={() => setClicked(true)}>
            {clicked ? 'Cliqué !' : 'Clique-moi'}
        </button>
    );
}
```

> L’intention devient explicite : l’état `clicked` détermine le texte du bouton.  
> Plus besoin de manipuler directement le DOM : React s’en charge.

---

## 2.3 Avantages concrets

| Avantage        | Description                                                      |
|-----------------|------------------------------------------------------------------|
| **Performance** | Moins de recalculs DOM, diff optimisé                            |
| **Lisibilité**  | Le code exprime *ce que* l’on veut, pas *comment*                |
| **Maintenance** | Chaque composant gère son propre état et rendu                   |
| **Testabilité** | Les composants sont des fonctions pures : prévisibles            |
| **Portabilité** | Même logique sur web, mobile (React Native) ou serveur (Next.js) |

> La clé du succès de React, c’est cette alliance : **Virtual DOM + Déclarativité**.  
> Ensemble, elles rendent l’interface à la fois fluide, stable et lisible.

---

## Exercice pratique

Reprenez votre composant “Hello World” et transformez-le en un petit compteur :

1. Ajoutez un bouton “+” et un bouton “–”.
2. Affichez la valeur du compteur au centre.
3. Observez comment React met automatiquement à jour le DOM.

> Objectif : ressentir la puissance de l’approche déclarative sans jamais toucher au DOM directement.

---

## En résumé

| Concept        | Rôle principal                               | Impact sur le développement |
|----------------|----------------------------------------------|-----------------------------|
| Virtual DOM    | Optimiser le rendu du navigateur             | Performance accrue          |
| Réconciliation | Comparer et mettre à jour efficacement       | Moins de bugs               |
| Déclarativité  | Décrire l’état attendu plutôt que les étapes | Code clair et prévisible    |

React n’est pas seulement un outil de rendu :  
c’est une **philosophie de simplification** du front-end.
