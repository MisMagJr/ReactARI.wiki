## Création d'un jeu Tic-tac-toe personnalisé en React

Dans cette deuxième partie, nous allons développer le jeu classique Tic-Tac-Toe, sauf que nous allons remplacer les "X" et "O" par les couleurs blue et rouge, ce jeu sera disponible directement sur notre navigateur avec la possibilité de jouer soit contre le robot, soit en multijoueur.

Cette partie nous permettra de manipuler et de toucher les différents aspects de React.

1- Clonez le repo ou forkez le:

`git clone https://github.com/MisMagJr/ReactARI tic-tac-toe`

Ce code de démarrage constitue la base de ce que nous allons construire. Nous avons fourni la mise en forme CSS ainsi qu'une bonne partie du code afin que vous puissiez vous concentrer sur la programmation du jeu.

En examinant le code, vous remarquerez que nous avons trois composants React :

`Square`
`Board`
`Game`

Le composant Square affiche un unique <button> et le Board affiche 9 cases. Le composant Game affiche un plateau avec des valeurs temporaires que nous modifierons plus tard. À ce stade, aucun composant n’est interactif.

2- Positionnez vous à la racine du dossier `tic-tac-toe` et éxecuter les commandes
```bash
npm install
npm start
```

Désormais l'application sera disponible sur [localhost:3000](http://localhost:3000) et toutes les modifications que vous apporteriez aux fichiers s'appliqueront en quasi-temps réel sur votre navigateur.

3- Complétez les fichier `Board.js` et `Square.js` et `Game.js` selon la documentation de chaque fonction.

4- Jusqu'à maintenant, à la fin de chaque partie, on est obligé d'utiliser le bouton reset pour recommencer une autre, le soucis est que ce bouton réinitialise le score des joueurs aussi. Pour régler ce problème, utiliser une fonction de cycle de vie d'un composant dans `Board.js` qui vérifie à la fin de chaque tour si il y a un gagnant ou si la partie est finie (plus de cases vides) et réinitialise que la grille en mettant à jour les scores si nécessaire.

## Pour aller plus loin: (Une fois la partie 3 finie)

Vous pouvez modifier la fonction `random` dans `Board.js` pour que l'indice envoyé ne soit pas un indice au hasard mais qu'il soit calculé pour empêcher le joueur de gagner et pour que l'ordinateur vise la victoire.