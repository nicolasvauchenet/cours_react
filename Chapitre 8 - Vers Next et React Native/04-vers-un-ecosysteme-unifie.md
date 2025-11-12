# Partie 4 — Vers un écosystème unifié

## 4.1 Comprendre la convergence : React, Next.js et React Native

React, Next.js et React Native ne sont pas trois technologies différentes,  
mais trois **visages du même écosystème**.  
Ils partagent une philosophie commune — composants, Hooks, état, props —  
et ne diffèrent que par **leur environnement d’exécution**.

| Environnement    | Cible principale       | Rendu           | Particularités                    |
|------------------|------------------------|-----------------|-----------------------------------|
| **React**        | Navigateur Web         | Client-side     | SPA, interactions riches          |
| **Next.js**      | Serveur + Web          | SSR / SSG / ISR | SEO, performance, structure       |
| **React Native** | Mobile (iOS / Android) | Natif           | UX fluide, accès aux APIs système |

> “Trois outils, une même idée : composer l’interface comme un langage.”

### Objectifs pédagogiques

- Relier les concepts entre React, Next.js et React Native.
- Identifier les points de convergence techniques et culturels.
- Comprendre comment partager du code entre environnements.

---

## 4.2 Partager la logique entre projets

Une partie du code React peut être **mutualisée** entre web et mobile :  
la logique métier, les Hooks personnalisés, voire certains composants.

### Exemple : un Hook commun

```javascript
// src/hooks/useCurrentTime.js
import {useEffect, useState} from "react";

export function useCurrentTime() {
    const [time, setTime] = useState(new Date().toLocaleTimeString());

    useEffect(() => {
        const interval = setInterval(
            () => setTime(new Date().toLocaleTimeString()),
            1000
        );
        return () => clearInterval(interval);
    }, []);

    return time;
}
```

```javascript
// Web (React ou Next.js)
import {useCurrentTime} from "../hooks/useCurrentTime";

export function Clock() {
    return <p>🕒 {useCurrentTime()}</p>;
}
```

```javascript
// Mobile (React Native)
import {Text} from "react-native";
import {useCurrentTime} from "../hooks/useCurrentTime";

export function ClockNative() {
    return <Text>🕒 {useCurrentTime()}</Text>;
}
```

> Même Hook, deux rendus.  
> Ce principe de **code sharing** permet d’unifier les logiques métier sans dupliquer les efforts.

---

## 4.3 Le futur : universalité et code partagé

L’écosystème React évolue vers une **universalité** du développement :  
un même langage, une même logique, plusieurs plateformes.

- **Next.js** simplifie la performance et le SEO côté serveur.
- **React Native** ouvre la voie à l’expérience mobile.
- Des outils comme **Expo Router** ou **React Native Web** permettent déjà de fusionner les deux mondes.

> “Le développeur React de demain écrira du code sans se demander : web ou mobile ?”

---

## 4.4 Quand et pourquoi choisir

| Objectif principal          | Technologie adaptée | Raisons du choix                      |
|-----------------------------|---------------------|---------------------------------------|
| Application web classique   | React               | Simplicité, maîtrise, liberté         |
| Site SEO / à forte audience | Next.js             | Performance, SSR, structure           |
| Application mobile native   | React Native        | Expérience fluide, APIs natives       |
| Écosystème global unifié    | Combinaison         | Logique partagée, maintenance réduite |

> Le bon choix n’est pas technologique, mais contextuel : **quelle expérience souhaitez-vous créer ?**

---

## Mise en pratique

### Objectif

Créer une logique commune entre deux environnements :

- Un composant `Clock` sur le web (Next.js).
- Un composant `ClockNative` sur mobile (React Native).  
  Les deux utilisent le même Hook `useCurrentTime`.

> **Challenge bonus :** factoriser le code dans un dossier `shared/` et le réutiliser dans deux projets distincts.

---

## En résumé

| Principe clé        | Effet direct                       | Valeur apportée                 |
|---------------------|------------------------------------|---------------------------------|
| Philosophie commune | Même logique, différents contextes | Apprentissage transversal       |
| Code partagé        | Réduction de la duplication        | Maintenabilité et cohérence     |
| Universalité        | Web, mobile, serveur unifiés       | Vision globale du développement |

> **À retenir :** React n’est plus un outil, c’est une langue.  
> Et Next.js et React Native sont ses dialectes : différents accents, même grammaire.
