# Partie 1 — Comprendre les rendus dans le monde React

## 1.1 Les approches de rendu : CSR, SSR, SSG, ISR

React peut s’exécuter **dans le navigateur**, **sur un serveur**, ou **à la construction du site**.  
Chaque approche a ses avantages, selon le type d’application, la fréquence des mises à jour et les besoins en
performance.

> “Ce qui change, ce n’est pas le code, mais l’endroit où il respire.”

### Objectifs pédagogiques

- Comprendre les modes de rendu : **CSR**, **SSR**, **SSG**, **ISR**.
- Identifier les avantages et limites de chaque approche.
- Savoir quand utiliser l’un ou l’autre selon le projet.

---

## 1.2 Client-Side Rendering (CSR)

Le **CSR** (Client-Side Rendering) est le mode de rendu standard de React.  
Tout le contenu est généré **dans le navigateur**, après le chargement du JavaScript.

### Schéma simplifié

```console
[Serveur] --HTML vide--> [Navigateur] --Télécharge JS--> [React rend la page]
```

### Avantages

- Application très interactive.
- Chargement partiel et transitions rapides entre vues.
- Moins de charge serveur.

### Inconvénients

- Mauvais SEO si les bots n’exécutent pas JavaScript.
- Premier affichage lent sur connexions faibles.

---

## 1.3 Server-Side Rendering (SSR)

Le **SSR** (Server-Side Rendering) rend les pages **avant** qu’elles arrivent au navigateur.  
Le serveur exécute React, génère un HTML complet, puis l’envoie au client.

### Schéma simplifié

```console
[Serveur] --HTML complet--> [Navigateur] --Hydration React--> [Page interactive]
```

### Avantages

- Excellent SEO : le contenu est déjà dans le HTML.
- Temps de premier rendu plus rapide.
- Données toujours à jour.

### Inconvénients

- Requêtes serveur plus fréquentes.
- Coût plus élevé côté infrastructure.

> “Le SSR, c’est du React avec une touche d’élégance serveur.”

---

## 1.4 Static Site Generation (SSG)

Le **SSG** (Static Site Generation) génère toutes les pages **à la build**, avant la mise en ligne.  
Les fichiers HTML sont ensuite servis tels quels, sans recalcul.

### Schéma simplifié

```console
[Build] -> [Pages HTML statiques] -> [Serveur ou CDN]
```

### Avantages

- Vitesse maximale (aucun calcul serveur à chaque requête).
- Coût minimal (hébergement statique).
- Parfait pour les sites à contenu stable : blogs, documentations.

### Inconvénients

- Rebuild nécessaire pour chaque mise à jour.
- Moins flexible sur les données dynamiques.

---

## 1.5 Incremental Static Regeneration (ISR)

L’**ISR** combine la performance du SSG et la fraîcheur du SSR.  
Next.js peut régénérer certaines pages **à intervalles réguliers**, sans reconstruire tout le site.

### Schéma simplifié

```console
[CDN sert page statique] -> [Next.js la régénère toutes les X secondes]
```

### Avantages

- Pages statiques rapides, mais actualisées automatiquement.
- Idéal pour les contenus semi-dynamiques : produits, articles récents, etc.

### Inconvénients

- Mise à jour non instantanée.
- Plus complexe à déboguer.

---

## Mise en pratique

### Objectif

Créer un mini-projet Next.js qui affiche :

- Une page d’accueil rendue côté serveur (`getServerSideProps`).
- Une page de blog générée statiquement (`getStaticProps`).
- Une page de produits mise à jour toutes les 30 secondes (`revalidate` avec ISR).

> **Challenge bonus :** mesurer le temps de chargement initial entre chaque mode de rendu.

---

## En résumé

| Mode de rendu | Où se fait le rendu ? | Performance | SEO | Cas d’usage typique                |
|---------------|-----------------------|-------------|-----|------------------------------------|
| CSR           | Navigateur (client)   | ⚡⚡⚡         | ⚠️  | Applications SPA                   |
| SSR           | Serveur               | ⚡⚡          | ✅   | Sites dynamiques                   |
| SSG           | Build (compile time)  | ⚡⚡⚡⚡        | ✅   | Blogs, docs, pages statiques       |
| ISR           | CDN + régénération    | ⚡⚡⚡⚡        | ✅   | E-commerce, contenu semi-dynamique |

> **À retenir :** comprendre ces rendus, c’est savoir où React vit, et pourquoi il y respire mieux à certains endroits
> qu’à d’autres.
