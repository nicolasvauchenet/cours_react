# Partie 3 — Gestion du style

## 3.1 Les approches possibles

Styler une application React, c’est choisir un **équilibre entre expressivité, isolation et performance**.  
React ne dicte aucun standard — c’est au développeur de sélectionner la méthode la plus adaptée à son contexte.

> “Le style n’est pas qu’une question de pixels : c’est une question d’organisation.”

Les principales approches modernes sont :

| Approche               | Caractéristiques principales                 | Cas d’usage recommandé                  |
|------------------------|----------------------------------------------|-----------------------------------------|
| **CSS classique**      | Séparation stricte HTML / CSS, global        | Petits projets, sites statiques         |
| **CSS Modules**        | Portée locale par composant                  | Projets structurés, logique simple      |
| **Styled Components**  | Styles déclarés en JS, dynamiques et isolés  | Design systems, theming avancé          |
| **Tailwind CSS**       | Framework utilitaire, classes préconfigurées | Prototypage rapide, cohérence visuelle  |
| **Emotion / Stitches** | Alternatives modernes à Styled Components    | Projets complexes à fort besoin de perf |

---

## 3.2 CSS Modules : l’isolation sans douleur

Les **CSS Modules** permettent de créer des classes **locales** à un composant.  
Chaque nom de classe est transformé en identifiant unique lors du build.

```css
/* Button.module.css */
.primary {
    background-color: #1e90ff;
    color: white;
    border: none;
    padding: 0.6rem 1.2rem;
    border-radius: 4px;
}
```

```jsx
// Button.jsx
import styles from "./Button.module.css";

export function Button({label}) {
    return <button className={styles.primary}>{label}</button>;
}
```

> Résultat : aucun risque de collision entre classes — même avec des noms identiques dans d’autres fichiers.

### Avantages

- Simple à intégrer avec Vite, CRA, Next.js, etc.
- Portée locale automatique.
- Compatible avec les media queries et les pseudo-sélecteurs.

### Limites

- Syntaxe moins déclarative que le style en JS.
- Pas de logique conditionnelle directe.

---

## 3.3 Styled Components : le style dans le code

Les **Styled Components** introduisent une nouvelle approche :  
le **style devient un composant**.  
Chaque élément visuel peut être décrit avec du JavaScript, tout en profitant du typage et des props.

```jsx
import styled from "styled-components";

const Button = styled.button`
  background: ${({primary}) => (primary ? "#1e90ff" : "#ccc")};
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 4px;
  cursor: pointer;

  &:hover {
    background: ${({primary}) => (primary ? "#187bcd" : "#aaa")};
  }
`;
```

> Ce modèle favorise la **composition** des styles et la **cohérence visuelle** dans tout le projet.

### Avantages

- Syntaxe fluide et proche du JSX.
- Gestion native des thèmes (`ThemeProvider`).
- Styles dynamiques selon les props.
- Typage compatible TypeScript.

### Limites

- Couplage plus fort entre logique et style.
- Coût en performance sur de très gros projets.

---

## 3.4 Tailwind CSS : la vitesse au service de la cohérence

**Tailwind** est une approche utilitaire :  
au lieu d’écrire du CSS, on assemble des **classes prédéfinies** directement dans le JSX.

```jsx
<button className="
    bg-blue-500
    text-white
    font-semibold
    py-2
    px-4
    rounded
    hover:bg-blue-600">
    Valider
</button>
```

> L’idée : tout styliser via des classes concises, pour **prototyper plus vite** et garder un design uniforme.

### Avantages

- Ultra rapide pour construire des interfaces cohérentes.
- Forte productivité et adoption massive.
- Système de thèmes, breakpoints et variantes intégré.

### Limites

- JSX parfois illisible si trop de classes.
- Nécessite une bonne connaissance de la grille Tailwind.
- Style moins explicite sans documentation visuelle.

---

## 3.5 Bonnes pratiques générales

### Séparation claire des responsabilités

- Le **composant** gère la logique.
- Le **style** gère la présentation.
- Ne pas mélanger les deux à l’excès, même avec les styled components.

### Cohérence visuelle

- Centraliser les couleurs, tailles et polices dans un **design token** (ex : `theme.js` ou `tailwind.config.js`).
- Toujours **documenter les styles communs** : boutons, typographies, marges, etc.

### Accessibilité

- Utiliser des contrastes suffisants (WCAG).
- Préférer les unités relatives (`rem`, `%`) aux pixels fixes.
- Tester les interactions au clavier et au lecteur d’écran.

---

## Exercice de mise en pratique

1. Reprenez votre mini-projet et appliquez une stratégie de style cohérente.
2. Créez un **design token** central (`theme.js` ou `tailwind.config.js`).
3. Implémentez au moins **un composant styled** et **un composant modulaire**.
4. Comparez la lisibilité et la rapidité de chaque approche.

> Bonus : ajoutez un “Dark Mode” via un `ThemeProvider` ou une classe Tailwind globale.

---

## En résumé

Styler en React, c’est choisir entre **isolation**, **vitesse** et **expressivité**.  
Aucune méthode n’est universelle : l’essentiel est la **cohérence d’équipe**.

| Approche          | Point fort principal           | Idéal pour…               |
|-------------------|--------------------------------|---------------------------|
| CSS Modules       | Simplicité et isolation locale | Projets structurés        |
| Styled Components | Dynamisme et expressivité      | Design systems modulaires |
| Tailwind CSS      | Rapidité et cohérence visuelle | Prototypage ou MVP        |

> “Le style, ce n’est pas une couche après le code.  
> C’est le langage visuel du code lui-même.”
