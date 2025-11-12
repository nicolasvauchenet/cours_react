# Chapitre 8 — Vers Next.js et React Native

Apprendre React, c’est maîtriser un langage d’interface.  
Découvrir Next.js et React Native, c’est apprendre à l’écrire dans d’autres alphabets.

---

## Contexte et raison d’être

Jusqu’ici, nos applications React ont vécu **dans le navigateur** : elles se rendaient côté client, chargées par
JavaScript, et servaient une seule page (SPA).  
Mais dans l’écosystème moderne, React ne se limite plus au web.  
Il peut désormais s’exécuter **sur un serveur** (Next.js) ou **sur un téléphone** (React Native).

Ces deux frameworks ont un objectif commun :  
étendre la puissance de React à d’autres environnements, tout en gardant sa logique déclarative et ses Hooks familiers.

> Avant : React était un framework de navigateur.  
> Maintenant : c’est une grammaire universelle pour construire des interfaces partout.

---

## Définition simplifiée

**Next.js**  
Un framework basé sur React, conçu pour le **rendu côté serveur (SSR)**, la **génération statique (SSG)**, et la
**régénération incrémentale (ISR)**.  
Il améliore les performances, le référencement (SEO) et la structure des applications web.

**React Native**  
Une déclinaison de React pour créer des **applications mobiles natives** (iOS, Android) en JavaScript.  
Les composants React deviennent des éléments natifs (`View`, `Text`, `Image`), tout en conservant la logique du React
classique.

**Expo**  
Un outil qui simplifie le développement mobile avec React Native, sans configuration complexe (similaire à
`create-react-app` pour le mobile).

> “Next.js vous fait gravir le web. React Native vous fait tenir le monde dans la main.”

---

## Place dans l’écosystème ou le cycle d’apprentissage

```console
[Communication avec le backend] → [Vers Next.js et React Native] → [Architecture complète et déploiement]
```

Ce chapitre marque le passage du **React pur** vers des environnements concrets :  
le **serveur**, pour des sites plus rapides et SEO-friendly,  
et le **mobile**, pour des expériences immersives sur iOS et Android.  
C’est l’étape où le développeur React devient un **développeur multiplateforme**.

---

## Pourquoi c’est important

| Sans frameworks complémentaires   | Avec Next.js / React Native                          |
|-----------------------------------|------------------------------------------------------|
| Application limitée au navigateur | Applications web, serveur et mobile unifiées         |
| SEO difficile                     | Rendu serveur optimisé pour les moteurs de recherche |
| Aucune version mobile native      | Expérience fluide sur smartphone                     |
| Code redondant entre plateformes  | Logique partagée entre web et mobile                 |
| React isolé                       | Écosystème complet et évolutif                       |

> Next.js et React Native permettent de prolonger la vie du même code sur plusieurs supports, sans réécrire toute la
> logique.

---

## Une approche à la fois technique et culturelle

Explorer Next.js et React Native, c’est élargir sa vision du développement React.  
Ces outils exigent de penser **l’expérience utilisateur à plusieurs vitesses** :  
temps de chargement, environnement matériel, connectivité, SEO…

- **Performance** : anticiper le rendu avant l’arrivée du JavaScript.
- **Universalité** : concevoir des interfaces qui vivent partout.
- **Continuité** : partager les logiques, les styles et les composants.

> “Le futur du front, ce n’est pas un navigateur. C’est un écosystème.”

---

## Ce que ce chapitre va explorer

| Partie | Titre de la section                       | Objectif principal                                |
|--------|-------------------------------------------|---------------------------------------------------|
| 1      | Comprendre les rendus dans le monde React | Découvrir CSR, SSR, SSG et ISR                    |
| 2      | Introduction à Next.js                    | Structurer et rendre une application côté serveur |
| 3      | Introduction à React Native               | Construire des interfaces mobiles en React        |
| 4      | Vers un écosystème unifié                 | Relier le web, le mobile et la logique partagée   |

Chaque fiche présentera un exemple concret, un mini-projet “Hello World” et une réflexion sur les
**points communs entre les plateformes**.

---

## En résumé

Next.js et React Native ouvrent les frontières du React classique.  
Ils partagent la même philosophie, mais changent de terrain de jeu.

- Next.js : **le React du web moderne**, rapide et SEO-friendly.
- React Native : **le React du monde mobile**, fluide et natif.
- Ensemble : une base commune pour des expériences cohérentes et connectées.

> “React vous apprend à construire des interfaces.  
> Next.js et React Native vous apprennent à les faire voyager.”

---

## Pour aller plus loin

- **Documentation officielle Next.js** — [https://nextjs.org/docs](https://nextjs.org/docs)
- **Documentation officielle React Native** — [https://reactnative.dev/](https://reactnative.dev/)
- **Expo** — [https://expo.dev/](https://expo.dev/)
- **Comparatif SSR/SSG/ISR** — Blog Vercel : [https://vercel.com/blog](https://vercel.com/blog)
