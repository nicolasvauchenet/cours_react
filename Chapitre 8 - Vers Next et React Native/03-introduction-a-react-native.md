# Partie 3 — Introduction à React Native

## 3.1 Du web au mobile : un même langage, deux mondes

**React Native** permet de créer des applications **mobiles natives** avec la même logique que React.  
Au lieu de manipuler le DOM du navigateur, il utilise des **composants natifs** (boutons, vues, textes) et les relie au
système Android ou iOS.

> “Avec React Native, le même cerveau JavaScript contrôle un nouveau corps.”

### Objectifs pédagogiques

- Comprendre la différence entre **React Web** et **React Native**.
- Découvrir les composants et styles natifs (`View`, `Text`, `StyleSheet`).
- Construire une première application mobile avec **Expo**.

---

## 3.2 Les bases de React Native

Les composants HTML (`div`, `p`, `img`) n’existent plus.  
Ils sont remplacés par des **éléments natifs**, rendus par les APIs mobiles.

| Web (React) | Mobile (React Native)                |
|-------------|--------------------------------------|
| `<div>`     | `<View>`                             |
| `<p>`       | `<Text>`                             |
| `<img>`     | `<Image>`                            |
| `<button>`  | `<Pressable>` / `<TouchableOpacity>` |

### Exemple minimal

```javascript
import {View, Text, Button} from "react-native";

export default function App() {
    return (
        <View style={{flex: 1, justifyContent: "center", alignItems: "center"}}>
            <Text>Bonjour, React Native !</Text>
            <Button title="Cliquez-moi" onPress={() => alert("Hello mobile")}/>
        </View>
    );
}
```

> Ce code crée une application mobile réelle, rendue par le moteur natif (pas une page web).

---

## 3.3 Le style en React Native

React Native n’utilise pas de CSS classique, mais un système de styles inspiré de Flexbox.

### Exemple

```javascript
import {StyleSheet, View, Text} from "react-native";

const styles = StyleSheet.create({
    container: {
        flex: 1,
        justifyContent: "center",
        alignItems: "center",
        backgroundColor: "#1e1e1e",
    },
    title: {
        color: "#fff",
        fontSize: 24,
        fontWeight: "bold",
    },
});

export default function App() {
    return (
        <View style={styles.container}>
            <Text style={styles.title}>Hello Native World 🌍</Text>
        </View>
    );
}
```

> `StyleSheet` permet de déclarer les styles comme des objets JavaScript,  
> avec une syntaxe proche de CSS mais adaptée au mobile.

---

## 3.4 Expo : le moyen le plus simple de commencer

**Expo** est un environnement de développement qui simplifie la création et le test d’applications React Native.

### Installation

```console
npm install -g expo-cli
expo init my-first-native-app
cd my-first-native-app
npm start
```

Ensuite, scannez le QR code affiché dans le terminal avec l’application **Expo Go** (iOS / Android).  
L’application se lance sur votre téléphone, en temps réel.

> “Avec Expo, votre téléphone devient votre navigateur de développement.”

---

## 3.5 Navigation et multi-écrans

Les applications React Native n’utilisent pas de routes, mais une **stack de navigation** (comme un historique mobile).

### Exemple avec React Navigation

```console
npm install @react-navigation/native @react-navigation/native-stack
```

```javascript
import {NavigationContainer} from "@react-navigation/native";
import {createNativeStackNavigator} from "@react-navigation/native-stack";
import {View, Text, Button} from "react-native";

const Stack = createNativeStackNavigator();

function HomeScreen({navigation}) {
    return (
        <View>
            <Text>Accueil</Text>
            <Button title="Aller au profil" onPress={() => navigation.navigate("Profile")}/>
        </View>
    );
}

function ProfileScreen() {
    return (
        <View>
            <Text>Profil utilisateur</Text>
        </View>
    );
}

export default function App() {
    return (
        <NavigationContainer>
            <Stack.Navigator>
                <Stack.Screen name="Accueil" component={HomeScreen}/>
                <Stack.Screen name="Profile" component={ProfileScreen}/>
            </Stack.Navigator>
        </NavigationContainer>
    );
}
```

> Chaque écran est un composant React.  
> La navigation fonctionne comme une pile : on pousse (`navigate`) et on revient (`goBack`).

---

## Mise en pratique

### Objectif

Créer une mini-application **React Native avec Expo** :

- Écran d’accueil avec un bouton.
- Navigation vers un écran “Profil”.
- Styles personnalisés avec `StyleSheet`.

> **Challenge bonus :** afficher la date et l’heure actuelles avec `useEffect()`.

---

## En résumé

| Concept clé     | Equivalent Web         | Effet direct                    | Valeur ajoutée           |
|-----------------|------------------------|---------------------------------|--------------------------|
| `View` / `Text` | `div` / `p`            | Composants natifs réels         | Expérience fluide        |
| `StyleSheet`    | CSS en JS              | Styles cohérents cross-platform | Code propre              |
| `Navigation`    | Router                 | Navigation mobile intuitive     | Multi-écrans simple      |
| Expo            | CRA (Create React App) | Démarrage rapide                | Test immédiat sur mobile |

> **À retenir :** React Native ne simule pas le mobile — il **est** mobile.  
> Votre code JavaScript devient une application native, sans quitter l’écosystème React.
