# Chapitre 7 — Communication avec le backend

Le frontend sans backend, c’est un théâtre sans coulisses : tout paraît vivant, mais rien ne se passe derrière.

---

## Contexte et raison d’être

Jusqu’ici, nos applications React ont vécu **en vase clos** : elles manipulaient un état local ou global, mais sans
réelle source de données externe.  
Dans le monde réel, pourtant, presque toutes les applications doivent **échanger avec un serveur** : récupérer une liste
d’utilisateurs, envoyer un formulaire, sauvegarder un score, afficher des statistiques en temps réel…

Cette communication se fait grâce aux **API** (Application Programming Interfaces), des points d’entrée qui permettent à
notre application d’obtenir ou d’envoyer des informations à un backend.  
En React, cet échange est **asynchrone**, car il dépend de la réponse du serveur.  
Cela implique donc de gérer trois états : **chargement**, **réussite** et **erreur**.

> Avant : des applications autonomes, limitées à des données locales.  
> Après : des interfaces connectées au monde, dynamiques et toujours à jour.

---

## Définition simplifiée

**Backend**  
La partie serveur d’une application : il stocke les données, applique la logique métier et répond aux requêtes HTTP.

**API (Application Programming Interface)**  
Un ensemble d’**endpoints** permettant à un client (comme React) de communiquer avec le serveur via des requêtes HTTP.

**Fetch / Axios**  
Des outils pour exécuter ces requêtes depuis le navigateur.

**React Query / SWR**  
Des bibliothèques qui automatisent la récupération, le cache et la mise à jour des données côté client.

> “L’API, c’est la langue commune entre votre application et le monde extérieur.”

---

## Place dans l’écosystème ou le cycle d’apprentissage

```console
[Gestion d’état] → [Communication avec le backend] → [Architecture complète et déploiement]
```

Après avoir appris à gérer l’état local et global, l’apprenant découvre comment cet état peut être **alimenté par des
données externes**.  
Ce chapitre introduit la logique de communication avec le monde serveur, première étape vers des applications *
*connectées et dynamiques**.

---

## Pourquoi c’est important

| Sans backend                  | Avec backend                           |
|-------------------------------|----------------------------------------|
| Données figées dans le code   | Données dynamiques et réelles          |
| Aucune persistance            | Sauvegarde et historique des actions   |
| État uniquement côté client   | Synchronisation client / serveur       |
| Pas de collaboration ni d’API | Communication entre services multiples |
| Application isolée            | Application connectée et évolutive     |

> C’est le backend qui donne vie, mémoire et sens à vos composants.

---

## Une approche à la fois technique et culturelle

Apprendre à communiquer avec le backend, c’est comprendre la **logique du réseau** :  
le temps, l’attente, la fiabilité, la gestion des erreurs.  
Mais c’est aussi apprendre la **coopération** : deux entités (frontend et backend) qui travaillent ensemble, chacune
avec ses contraintes.

- **Rigueur** : comprendre les formats, protocoles et statuts HTTP.
- **Clarté** : séparer la logique de données du rendu visuel.
- **Responsabilité** : gérer les erreurs, protéger les requêtes, informer l’utilisateur.

> “Le réseau, c’est comme une conversation : il faut écouter avant de répondre.”

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section                               | Objectif principal                              |
|--------|---------------------------------------------------|-------------------------------------------------|
| 1      | Les fondements de la communication client-serveur | Comprendre les requêtes et réponses HTTP        |
| 2      | Gestion du cycle de données dans React            | Maîtriser chargement, erreur et synchronisation |
| 3      | Outils modernes : React Query et SWR              | Automatiser et fiabiliser les échanges réseau   |
| 4      | Structurer la communication dans l’application    | Organiser le code pour une architecture claire  |

Chaque fiche inclura **un exemple concret**, une **mise en pratique**, et une **réflexion sur les bonnes pratiques** de
communication avec le backend.

---

## En résumé

Le backend donne une âme persistante à votre application : il relie les actions de l’utilisateur à des données
réelles.  
C’est le point où le code devient **utile**, car il commence à interagir avec le monde extérieur.

- Le frontend affiche, le backend répond.
- Le fetch relie les deux.
- Les bibliothèques modernes fluidifient la conversation.

> “Connecter une application, c’est lui donner une mémoire, une voix et un écho.”

---

## Pour aller plus loin

- **MDN Web Docs — Fetch API** :
  [https://developer.mozilla.org/fr/docs/Web/API/Fetch_API](https://developer.mozilla.org/fr/docs/Web/API/Fetch_API)
- **Axios GitHub Repository** : [https://github.com/axios/axios](https://github.com/axios/axios)
- **TanStack Query (React Query)** : [https://tanstack.com/query/latest](https://tanstack.com/query/latest)
- **SWR (Vercel)** : [https://swr.vercel.app/](https://swr.vercel.app/)
