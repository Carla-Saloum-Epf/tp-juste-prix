# tp-juste-prix
jeu ou on devine le prix entre 1 et 100

## Contexte
projet d'un mini jeux pour pouvoir montrer qu'on sait gérer les commit et savoir faire un salon sur GitHub et pouvoir le récupérer.

## Objectifs
- Faire deviner un nombre entier entre 1 et 100.
- Donner des indices (« plus grand » ou « plus petit »).
- Vérifier les saisies invalides et compter le nombre d'essais jusqu'à la victoire.

## Ce qui est fait
- Tirage aléatoire avec `Random` (`nextInt(100) + 1`)
- Boucle `while` et lecture utilisateur via `Scanner`
- Validation des entrées non entières (`hasNextInt()`)
- Conditions `if / else if / else` pour les indices et le message de fin
- Compteur d'essais affiché à la victoire
- Séparation `Main.java` / `Jeux.java` à la racine du dépôt

## Outils
- Java 
- GitHub

## Comment le lancer
1. Ouvre le terminal en allant sur code en vert en haut a droite puis cliquer sur codespaces .
2. puis écrire dans le terminale pour pouvoir lancer le jeux :
   javac -encoding UTF-8 Main.java Jeux.java
