# Partie 1 — Le contexte et la philosophie de React

## 1.1 Genèse et origines

React est né d’un problème concret : **les interfaces web étaient devenues impossibles à maintenir**.  
Au début des années 2010, les applications web modernes (Facebook, Gmail, Twitter…) géraient des milliers d’interactions
dynamiques.  
Le code JavaScript impératif – basé sur des sélecteurs et des manipulations du DOM – devenait
**fragile, verbeux et imprévisible**.

Chez Facebook, les ingénieurs faisaient face à un défi :  
chaque modification du fil d’actualité cassait un autre morceau de l’interface.  
Jordan Walke, un développeur de l’équipe, imagine alors un système où l’UI se
**reconstruit automatiquement à partir de l’état**.

> “Le DOM, c’est lent. Mais la logique humaine l’est encore plus quand on doit tout mettre à jour à la main.”

C’est ainsi que naît React : une **bibliothèque minimaliste** fondée sur une idée simple mais radicale :
> *“L’interface est une fonction du state.”*  
> En d’autres termes, décrire le *résultat attendu*, pas la *suite d’actions* pour y arriver.

Cette approche allait transformer durablement le développement front-end.

---

## 1.2 Objectifs et principes fondateurs

React ne cherche pas à remplacer le web : il veut le **simplifier**.  
Sa philosophie repose sur quelques piliers durables.

### 1. Déclarativité

Décrire ce que l’on veut afficher, et non comment le construire.  
React s’occupe du “comment” à travers son moteur de rendu et le **Virtual DOM**.

### 2. Composition

Une interface est un assemblage de composants autonomes.  
Chaque composant peut être **testé, réutilisé et combiné** librement.

### 3. Unidirectionnalité des données

Les données circulent du parent vers l’enfant via les **props**.  
Ce flux unique garantit la **prévisibilité** du comportement de l’application.

### 4. Réactivité

Quand l’état change, React met automatiquement à jour l’interface.  
Le développeur ne manipule plus le DOM : il déclare les dépendances.

> “Le DOM est une conséquence, pas une action.”

---

## 1.3 Une rupture culturelle autant que technique

Avant React, chaque framework prétendait avoir *sa* bonne architecture : MVC, MVVM, MVP…  
React rejette cette logique : il ne donne pas de structure globale.  
C’est au projet de construire la sienne.

Cette neutralité a favorisé un **écosystème modulaire** et une **philosophie communautaire** :  
le partage, la collaboration et l’expérimentation.  
C’est cette ouverture qui explique la longévité du projet et son adoption massive.

| Ancienne approche                   | Vision React                            |
|-------------------------------------|-----------------------------------------|
| Frameworks lourds et prescriptifs   | Bibliothèque légère et flexible         |
| DOM manipulé directement            | DOM virtuel, diffé et optimisé          |
| Logique dispersée dans les fichiers | Logique centralisée dans les composants |
| Rendu impératif                     | Rendu déclaratif et prévisible          |

---

## Exercice de réflexion

Reprenez une page HTML simple (un bouton qui incrémente un compteur).  
Décrivez comment vous la feriez en JavaScript “classique”, puis imaginez comment React pourrait le simplifier.

> Que gagne-t-on à décrire l’interface comme une fonction du state plutôt qu’une suite d’instructions ?

---

## En résumé

| Principe             | Effet direct                 | Valeur apportée        |
|----------------------|------------------------------|------------------------|
| Déclarativité        | Code plus lisible            | Maintenance facilitée  |
| Composition          | Réutilisation des composants | Cohérence visuelle     |
| Flux unidirectionnel | Données prévisibles          | Moins d’effets de bord |
| Réactivité           | Mises à jour automatiques    | Expérience fluide      |

React n’a pas seulement changé la syntaxe du front-end.  
Il a changé **la façon de penser l’interface** : non plus comme un décor figé,  
mais comme un **état vivant**, rendu en continu par le code.
