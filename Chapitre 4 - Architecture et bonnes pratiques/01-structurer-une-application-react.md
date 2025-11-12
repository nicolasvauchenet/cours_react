# Partie 1 — Structurer une application React

## 1.1 Comprendre la logique d’architecture

Une application React n’est pas seulement un assemblage de composants :  
c’est un **système organisé** où chaque fichier, dossier et fonction doit avoir une raison d’exister.  
Structurer le projet, c’est le rendre **prévisible**, **lisible** et **évolutif**.

> “L’architecture, c’est ce qui reste quand on a tout oublié du code.”

Une bonne architecture répond à trois besoins fondamentaux :

- **Isolation** : chaque module a une responsabilité claire.
- **Réutilisation** : les composants sont indépendants et composables.
- **Évolutivité** : l’ajout de nouvelles fonctionnalités ne casse pas les anciennes.

---

## 1.2 Deux grandes approches d’organisation

### Par type de fichier (structure classique)

Organisation simple et intuitive, adaptée aux petits projets.

```text
src/
 ├── components/      # Composants réutilisables
 ├── hooks/           # Hooks personnalisés
 ├── pages/           # Pages principales
 ├── services/        # Logique de données (API, storage)
 ├── styles/          # Fichiers CSS globaux
 ├── utils/           # Fonctions utilitaires
 └── App.jsx
```

- ✅ Facile à comprendre au premier regard.
- ❌ Tendance à mélanger logique et présentation à mesure que le projet grandit.

---

### Par feature (structure modulaire)

Approche moderne : chaque “feature” (fonctionnalité) devient un module autonome.

```text
src/
 ├── features/
 │   ├── auth/
 │   │   ├── components/
 │   │   ├── hooks/
 │   │   ├── services/
 │   │   └── index.js
 │   ├── todos/
 │   │   ├── components/
 │   │   ├── hooks/
 │   │   ├── services/
 │   │   └── index.js
 ├── shared/
 │   ├── ui/
 │   ├── hooks/
 │   └── utils/
 └── App.jsx
```

- ✅ Chaque module contient sa logique complète.
- ✅ Facile à tester et à réutiliser ailleurs.
- ❌ Demande une discipline stricte et une convention de nommage claire.

> Cette approche s’inspire du principe DDD (*Domain-Driven Design*) : chaque domaine est autonome.

---

## 1.3 Hiérarchiser la logique

Un bon découpage sépare trois zones principales :

| Niveau             | Rôle principal                            | Exemple                     |
|--------------------|-------------------------------------------|-----------------------------|
| **Présentation**   | Composants d’affichage (UI, styles)       | Button, Card, Modal         |
| **Logique métier** | Hooks, services, validations              | useAuth, useForm, api.js    |
| **Infrastructure** | Configuration, routage, typage, contextes | router.jsx, types.ts, theme |

> On peut changer la logique métier sans toucher à la présentation, et inversement.

---

## 1.4 Les conventions essentielles

- Un **composant = un fichier** (`MyComponent.jsx`).
- Dossiers en **camelCase**, fichiers en **PascalCase** pour les composants.
- Exporte **une seule entité principale** par fichier (`export default`).
- Garde les imports **propres et explicites**.
- Préfère les **index.js** pour centraliser les exports.

```javascript
// src/features/auth/index.js
export * from "./components/LoginForm";
export * from "./hooks/useAuth";
```

> Une convention respectée, c’est du temps gagné à chaque lecture de code.

---

## 1.5 Exemple de structure pour un projet React complet

```text
src/
 ├── app/
 │   ├── App.jsx
 │   ├── router.jsx
 │   ├── providers.jsx
 │   └── index.css
 ├── features/
 │   ├── auth/
 │   ├── profile/
 │   └── dashboard/
 ├── shared/
 │   ├── ui/
 │   ├── hooks/
 │   ├── context/
 │   └── utils/
 ├── assets/
 │   ├── images/
 │   └── icons/
 └── tests/
```

---

## Exercice de mise en pratique

Reprenez votre mini-projet et :

1. Réorganisez votre dossier `src/` selon une approche **par feature**.
2. Créez un dossier `shared/ui` pour les composants réutilisables.
3. Documentez ta structure dans un fichier `ARCHITECTURE.md`.

> Bonus : dessinez votre architecture en diagramme (ex. : Mermaid ou Figma).

---

## En résumé

Une bonne architecture, c’est un projet **prévisible, cohérent et modulaire**.  
Elle rend le code plus facile à tester, à maintenir et à faire évoluer.

| Principe clé    | Impact direct                    |
|-----------------|----------------------------------|
| **Isolation**   | Composants autonomes             |
| **Lisibilité**  | Compréhension immédiate du code  |
| **Évolutivité** | Ajout de features sans refactor  |
| **Convention**  | Cohérence entre les développeurs |

> “L’architecture n’est pas une règle de style.  
> C’est un acte de bienveillance envers ton futur toi.”
