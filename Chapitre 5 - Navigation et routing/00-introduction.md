# Chapitre 5 — Navigation et routing

Naviguer, c’est donner du sens au mouvement : une application n’est vivante que si l’on peut s’y déplacer.

---

## Contexte et raison d’être

Dans les premières applications web, chaque clic rechargeait entièrement la page.  
Le serveur renvoyait un nouveau document HTML à chaque requête, provoquant un **temps d’attente** et une
**perte de contexte**.  
Avec l’arrivée des frameworks modernes comme React, le paradigme a changé : on ne recharge plus la page, on
**met à jour une vue**.

Le concept de **routing côté client** est né de cette évolution.  
Il permet de **changer d’écran sans recharger le site**, en synchronisant l’URL avec l’état interne de l’application.  
Le résultat : une expérience fluide, continue, où chaque interaction semble instantanée.

> **Avant React Router**, la navigation impliquait une rupture entre le front et le back.  
> **Avec React Router**, tout se passe côté client — les vues changent sans jamais perdre le fil.

---

## Définition simplifiée

**Routing**  
C’est le mécanisme qui associe une **URL** à un **composant** React.

**React Router**  
C’est la bibliothèque qui gère cette association et permet une **navigation dynamique** entre les vues.

**Single Page Application (SPA)**  
Une application qui n’a qu’une seule page HTML, mais dont le contenu change grâce au routing et au rendu réactif.

> **Astuce :** pensez le routing comme un **GPS interne** à votre application.  
> L’URL indique la “position”, React Router affiche la “vue correspondante”.

---

## Place dans l’écosystème ou le cycle d’apprentissage

```console
[Composants et Hooks] → [Navigation et routing] → [État global et logique applicative]
```

Le routing intervient **après la maîtrise des composants** :  
une fois capable d’afficher des éléments dynamiques, il s’agit de les organiser dans une
**structure de navigation cohérente**.  
C’est aussi une **porte d’entrée vers les architectures complexes**, où la gestion des états et des parcours
utilisateurs devient cruciale.

---

## Pourquoi c’est important

| Sans routing                          | Avec routing                               |
|---------------------------------------|--------------------------------------------|
| Navigation manuelle et limitée        | Navigation fluide et déclarative           |
| Rechargement complet des pages        | Mise à jour instantanée des vues           |
| URLs sans sens ni structure           | URLs sémantiques, lisibles et partageables |
| Difficulté à organiser les composants | Structure claire, par vues et contextes    |
| Aucune cohérence entre état et URL    | Synchronisation état / interface / adresse |

> Le routing donne à React la capacité de penser **en écrans**, pas seulement en composants.

---

## Une approche à la fois technique et culturelle

Maîtriser la navigation, c’est comprendre la logique **d’expérience utilisateur**.  
Une application bien routée raconte une histoire cohérente : chaque page a un sens, chaque lien mène quelque part.  
Cela exige à la fois de la rigueur (structure, conventions) et de l’intuition (parcours, lisibilité).

- **Clarté** : donner à chaque vue un rôle précis et identifiable.
- **Cohérence** : maintenir une continuité dans la navigation.
- **Accessibilité** : permettre à tous les utilisateurs d’y circuler simplement.

> “Une bonne application ne montre pas seulement des composants — elle guide un voyage.”

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section                      | Objectif principal                                |
|--------|------------------------------------------|---------------------------------------------------|
| 1      | Comprendre le routing côté client        | Situer le rôle du router et son fonctionnement    |
| 2      | Routes imbriquées et hiérarchie des vues | Créer une navigation modulaire et hiérarchique    |
| 3      | Redirections et garde de routes          | Sécuriser et orchestrer les parcours utilisateurs |
| 4      | Navigation avancée et gestion de l’état  | Lier le routing à la logique applicative globale  |

Chaque fiche développera un aspect du routing : théorie, code et mise en pratique concrète.

---

## En résumé

Le routing est la colonne vertébrale d’une application React : il lie les composants entre eux pour créer un tout
cohérent.

- Il transforme une collection de vues en une **expérience complète**.
- Il relie les **états internes** à la **navigation utilisateur**.
- Il prépare le terrain pour la **gestion avancée de l’état et de la sécurité**.

> Naviguer, c’est comprendre où l’on est, où l’on va, et comment le code vous y conduit.
