# Chapitre 7 — Communication avec le backend

Une application sans backend, c’est une île déserte : belle, mais sans échanges.

---

## Objectifs pédagogiques

À la fin de ce chapitre, l’apprenant sera capable de :

- Comprendre le rôle du **backend** dans le cycle de données d’une application React.
- Réaliser des **appels d’API** avec `fetch` ou `axios`.
- Gérer les **états de chargement**, **erreurs** et **réponses** dans l’interface.
- Mettre en place une **stratégie de mise à jour** des données (refetch, cache, polling).
- Utiliser des bibliothèques avancées comme **React Query** ou **SWR** pour automatiser la gestion des requêtes.

---

## Partie 1 — Les fondements de la communication client-serveur

### 1.1 Comprendre le rôle du backend

- Le backend comme source de vérité (base de données, logique métier).
- Les requêtes HTTP : `GET`, `POST`, `PUT`, `DELETE`.
- Le format de données JSON comme standard universel d’échange.

> “Le backend, c’est la mémoire collective ; le frontend, son interprète visuel.”

### 1.2 Requêtes simples avec `fetch`

- Utiliser `fetch()` pour interroger une API.
- Gérer les promesses (`then`, `catch`, `finally`).
- Afficher les données dynamiquement dans un composant React.

> Mise en pratique : afficher la liste des utilisateurs depuis `https://jsonplaceholder.typicode.com/users`.

---

## Partie 2 — Gestion du cycle de données dans React

### 2.1 États de chargement et d’erreur

- Créer trois états : `loading`, `error`, `data`.
- Rendre conditionnellement le rendu selon ces états.
- Gérer les erreurs réseau et les statuts HTTP.

> “Une bonne interface n’attend pas : elle informe.”

### 2.2 Mise à jour et synchronisation

- Rafraîchir les données après une action utilisateur.
- Comprendre la logique du **re-render** et du **re-fetch**.
- Implémenter des boutons “Actualiser” ou un polling régulier.

> Exercice : ajouter un bouton “Recharger les données” à la liste précédente.

---

## Partie 3 — Outils modernes : React Query et SWR

### 3.1 React Query : la gestion d’état côté serveur

- Concept de **server state** (différent du state client).
- Utiliser `useQuery()` et `useMutation()`.
- Gestion automatique du cache, du rechargement et des erreurs.
- Refetch automatique quand la connexion revient.

> Mise en pratique : construire un tableau de bord affichant et mettant à jour des données d’API en temps réel.

### 3.2 SWR : simplicité et réactivité

- Principe du *stale-while-revalidate* (afficher la donnée, puis la rafraîchir).
- Utiliser `useSWR()` pour interroger des endpoints REST.
- Comparaison rapide avec React Query.

> “SWR, c’est le réflexe naturel du navigateur : montrer d’abord, vérifier ensuite.”

---

## Partie 4 — Structurer la communication dans une application

### 4.1 Services et séparation des responsabilités

- Créer un dossier `/services` pour centraliser les appels d’API.
- Isoler la logique réseau du rendu UI.
- Faciliter le débogage et la réutilisation.

> Exemple : un `UserService.js` qui gère `getUsers()`, `createUser()`, `deleteUser()`.

### 4.2 Sécurité et bonnes pratiques

- Ne jamais exposer de clés API côté client.
- Gérer les tokens d’authentification (headers, JWT).
- Utiliser des variables d’environnement (`.env`).

> “La communication doit être fluide, mais pas naïve.”

---

## Synthèse

Connecter le frontend au backend, c’est relier deux mondes :  
celui de la donnée et celui de l’expérience utilisateur.  
Le développeur devient médiateur entre la logique serveur et l’interface visible.

- `fetch` et `axios` ouvrent la voie aux requêtes simples et directes.
- React Query et SWR automatisent la gestion des requêtes et du cache.
- Une architecture bien pensée sépare clairement **la donnée**, **la logique** et **l’affichage**.

> **Phrase-clé :** maîtriser la communication avec le backend, c’est apprendre à faire parler les machines sans qu’elles
> crient.
