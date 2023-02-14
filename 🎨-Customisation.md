# Customisation des codes
Dans la boucle de jeu, le joueur rencontra à 3 occasions des codes numériques :
1. Le code de début
2. Le code morse
3. Le code de désactivation de la bombe

Si vous modifiez les énigmes, vous devrez changer les codes dans la valise.


## Le code de début
```c++
const String codeCarteDiff1 = "746";
const String codeCarteDiff2 = "523";
const String codeCarteDiff3 = "108";
const String codeBomb = "1030";
```

Les constantes `codeCarteDiff` 1 -> 3. Stockent les valeurs des codes qui une fois rentrée ajuste le mode de difficulté.

## Le code morse
Il existe deux versions de la transmission morse short et . en short 
en fonction du niveau, l'étape du morse change : 
* Niveau 1 : Uniquement la version short du 3ème azimut est transmis
* Niveau 2 : Les trois azimuts sont transmis en short
* Niveau 3 : Les trois azimuts sont transmis intégralement

Un azimute indique une direction en degrés par rapport au nord depuis une position connue.
Dans le scénario actuel, les points de référence pour les directions sont Paris Boston et Moscou. Pour garder un scénario crédible, la bombe devrait se situer au croisement des trois droites.

Comme expliqué précédemment pour rajouté de la difficulté et de la variation aux énigmes, il existe deux versions de l'azimute : 
- Short : l'angle compris de 000 à 359 est transmis sur trois chiffes.
- Long : le nom de la ville de départ est transmis puis l'ange sur trois chiffre.
Dans les deux cas, la transmission recommence tant que le bon azimut n'est pas renseigné.

### Modification du code.
Après avoir défini les nouveaux azimuts et les villes de départs, modifier dans le fichier `ValiseBomb.ino` les azimuts sont définies lignes 88 -> 90.

```c++
//Store the corect azimut
const String azimut1 = "193";
const String azimut2 = "068";
const String azimut3 = "259";
```

Dans le fichier `Code Azimut.ino` vous trouverez les fonctions utilisées pour la transmission du code.
Nous prendrons l'exemple de paris. Il existe donc deux fonctions `paris();` et `shortparis();`. Qui transmettent respectivement  paris 193 et 193. Les deux fonctions stockent la trame à transmettre sous la forme d'un tableau.

```c++
uint32_t PARIS[] = { start, point, tiret, tiret, point, spaceL, point, tiret, spaceL, point, tiret, point, spaceL, point, point, spaceL, point, point, point, spaceL, point, tiret, tiret, tiret, tiret, spaceL, tiret, tiret, tiret, tiret, point, spaceL, point, point, point, tiret, tiret };
//                          |               p              |           a         |             r              |         i          |              s             |                     1                     |                   9                      |                3                  |
```

Les fonctions paris et shortparis prennent en argument le nombre d'éléments dans le tableau. Note : Si la transmission ne boucle pas, c'est surement à cause d'un mauvais argument.
