# Synthèse — Les bases techniques de React

React repose sur un principe simple : **l’interface est une fonction du state**.  
Chaque élément visible à l’écran dépend d’un ensemble de données — et quand ces données changent, React met
automatiquement à jour la vue.  
Cette idée, alliée à la syntaxe JSX et aux hooks, a profondément transformé la façon de penser le front-end.

---

## Les quatre piliers fondamentaux

### 1. JSX

Décrire l’interface directement dans le code, avec une syntaxe expressive qui combine HTML et JavaScript.  
JSX rend le rendu **déclaratif et lisible**, tout en restant 100 % JavaScript.

> “JSX, c’est la poésie du DOM : on déclare ce qu’on veut, React s’occupe du comment.”

### 2. Props

Permettre aux composants de **recevoir des données** et de rester réutilisables.  
Les props sont **immuables**, assurant la cohérence des rendus et la fiabilité du flux de données descendant.

> Une prop est un contrat entre parent et enfant : l’un fournit, l’autre affiche.

### 3. State et événements

Donner une **vie interne** au composant : le state change, le rendu se met à jour.  
Les événements (clics, saisies, etc.) connectent l’utilisateur au state, créant des interfaces réactives et prévisibles.

> Le state, c’est la mémoire du composant ; l’événement, c’est sa voix.

### 4. Hooks et cycle de vie

Grâce à `useState` et `useEffect`, les composants deviennent **autonomes et temporels** :  
ils savent réagir, se mettre à jour et se nettoyer sans jamais quitter la logique fonctionnelle.

> Les hooks ne remplacent pas les classes : ils réalisent enfin ce que les classes essayaient d’exprimer.

---

## Ce que ces bases changent réellement

| Avant React                      | Avec React                        |
|----------------------------------|-----------------------------------|
| DOM manipulé manuellement        | DOM virtuel, rendu automatique    |
| Code séparé en fichiers logiques | Code unifié : logique + interface |
| Rendu figé et difficile à tester | Interface réactive et prévisible  |
| Données isolées                  | Flux de données clair et maîtrisé |
| Gestion d’état complexe          | Hooks simples et explicites       |

> React a transformé le front-end en un **langage de composition** plutôt qu’un ensemble de manipulations.

---

## Vision globale

Ces concepts constituent le socle de toute application React.  
Ils forment une grammaire commune pour décrire **des interfaces vivantes**, où le code exprime des intentions plutôt que
des ordres.  
Une fois maîtrisés, ils ouvrent la voie à des architectures plus riches : context global, router, store, ou rendu
serveur.

> Comprendre JSX, les props, le state et les hooks, c’est comprendre *comment React pense*.

---

## En conclusion

Le cœur de React n’est pas dans sa complexité, mais dans sa cohérence :  
chaque composant **réagit** à son environnement et **reflète** son état interne.  
Ces bases techniques ne sont pas de la syntaxe à apprendre,  
mais une manière de **penser le code comme une conversation entre données et affichage**.

> “Ce n’est pas l’interface qui change le monde — c’est la façon dont elle réagit.”
