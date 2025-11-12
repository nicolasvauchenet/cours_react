# Chapitre 8 — Vers Next.js et React Native

Apprendre React, c’est apprendre à parler un langage universel.  
Découvrir Next.js et React Native, c’est apprendre à le parler partout.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Comprendre les différents modes de rendu : **CSR, SSR, SSG, ISR**.
- Identifier la structure et les particularités d’un projet **Next.js**.
- Créer une première application **Next.js** avec routes, pages et API.
- Comprendre les bases de **React Native** : composants, navigation, et déploiement mobile.
- Saisir les points communs et différences entre **React Web** et **React Mobile**.

---

## Partie 1 — Comprendre les rendus dans le monde React

### 1.1 Les différentes approches de rendu

- **CSR (Client-Side Rendering)** : le modèle React classique (tout est rendu dans le navigateur).
- **SSR (Server-Side Rendering)** : rendu côté serveur, rapide et SEO-friendly.
- **SSG (Static Site Generation)** : génération de pages statiques à la build.
- **ISR (Incremental Static Regeneration)** : hybridation entre statique et dynamique.

> “Next.js ne remplace pas React : il lui apprend à respirer avant d’arriver au navigateur.”

### 1.2 Pourquoi ces techniques comptent

- Améliorer le **SEO** (indexation des pages).
- Réduire le **temps de chargement** initial.
- Préparer le terrain pour des **applications universelles** (web, mobile, desktop).

> Exemple : un blog en SSR, un site e-commerce en ISR, un portfolio en SSG.

---

## Partie 2 — Introduction à Next.js

### 2.1 Structure d’un projet Next.js

- `/pages` : chaque fichier correspond à une route.
- `/public` : assets statiques.
- `/api` : endpoints côté serveur.
- `/components` : composants réutilisables.

> “Next.js, c’est React avec un serveur intégré et un sens de l’ordre.”

### 2.2 Rendu côté serveur et génération statique

- `getServerSideProps()` pour SSR : exécution à chaque requête.
- `getStaticProps()` et `getStaticPaths()` pour SSG.
- `revalidate` pour l’ISR : régénération automatique des pages.

> Mise en pratique : créer une page “Articles” qui charge des données depuis une API avec `getStaticProps()`.

---

## Partie 3 — Introduction à React Native

### 3.1 Du DOM au natif

- Composants natifs (`View`, `Text`, `Image`) à la place du DOM (`div`, `p`, `img`).
- Styles déclaratifs via **StyleSheet**.
- Compatibilité avec les Hooks, le Context et la logique React.

### 3.2 Navigation et APIs

- Utilisation de **React Navigation** pour gérer les écrans.
- Accès aux **APIs du téléphone** (caméra, GPS, stockage local).
- Utilisation d’**Expo** pour créer et tester rapidement une app mobile.

> “Avec React Native, votre code ne tourne plus dans un navigateur : il vit dans votre poche.”

---

## Partie 4 — Vers un écosystème unifié

### 4.1 Ce que partagent React, Next.js et React Native

- Même philosophie : composants, Hooks, Context, état.
- Logique JavaScript partagée, mais rendus différents.
- Possibilité de partager du code métier entre projets web et mobile.

### 4.2 Quand choisir quoi ?

| Contexte d’usage                   | Outil recommandé | Atout principal              |
|------------------------------------|------------------|------------------------------|
| Application web interactive        | React classique  | Simplicité et liberté        |
| Site SEO ou à chargement rapide    | Next.js          | Rendu serveur et performance |
| Application mobile multiplateforme | React Native     | Code partagé, rendu natif    |

> L’avenir de React est multiple : web, mobile, statique ou dynamique — à vous de choisir votre terrain de jeu.

---

## Synthèse

Next.js et React Native ne sont pas des concurrents de React, mais ses prolongements naturels.  
Ils permettent d’adapter la même philosophie de développement à **différents environnements**.  
Le développeur React devient ainsi un **créateur d’expériences universelles**, capables de vivre sur le web, le mobile,
et même le serveur.

- Next.js optimise le rendu et la performance.
- React Native ouvre la voie au mobile et à l’hybride.
- Ensemble, ils étendent la portée de votre savoir-faire React.

> **Phrase-clé :** maîtriser React, c’est avoir une base.  
> Explorer Next.js et React Native, c’est apprendre à coder sans frontières.
