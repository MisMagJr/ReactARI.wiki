##  Création d'une nouvelle appli React
**1. Créez une nouvelle application React**

Sur la console tapez:
```bash
npx create-react-app mon-app
```
Cette commande créera une nouvelle application React dans le dossier mon-app.

**2. Lancez l'application**

Toujours dans le terminal, éxécutez les commandes:
```bash
cd mon-app
npm start
```

La commande `npm start` permet de lancer l'application, ensuite elle sera disponible sur l'url `localhost:3000`

**3. Modifiez l'application**

Ouvrez l'application dans votre IDE de choix et modifier le fichier `src/App.js`.

Par exemple modifions le contenu de la balise `p`:


```
<p>
   Hello World
</p>
```


On remarque que les changements sont chargés en quasi temps réel sans à avoir relancer l'application.

Manipulons maintenant l'état d'un composant.

Tout d'abord modifions la classe `App`:

Remplacez le contenu du fichier `src/App.js` par:

```
import { Component } from "react";

class App extends Component {
  constructor(props) {
    super(props);
    this.state = { seconds: 0 };
  }

  tick() {
    this.setState(state => ({
      seconds: state.seconds + 1
    }));
  }

  componentDidMount() {
    this.interval = setInterval(() => this.tick(), 1000);
  }

  componentWillUnmount() {
    clearInterval(this.interval);
  }

  render() {
    return (
        <div>
          Secondes : {this.state.seconds}
        </div>
    );
  }
}

export default App;
```

On peut remarquer qu'on a implémenter un compteur qui change chaque secondes.

Explication:

- Dans le constructeur, on initialise l'état du compteur à 0.
- La fonction `tick` incrémente ce compteur d'un pas avec la fonction `setState` et du coup déclenche un raffrachissement du composant.
- La fonction `componentDidMount` est éxecuté lors du premier rendu, donc c'est une place idéale pour initialiser notre compteur on appelant la fonction `tick` chaque seconde.
- On clear le compteur dans la fonction `componentWillUnmount`.
- La fonction `render` définit le composant dans le `DOM` et du coup dans notre cas il s'agit d'une `div` contenant la valeur de `this.state.seconds`, qui change chaque seconde, ce qui entraine une mise à jour de  la valeur dans l'UI.