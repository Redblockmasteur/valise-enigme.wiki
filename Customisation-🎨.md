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
Il existe deux version de la transmission morse short et . en short 
En fonction du niveau, l'étape du morse change : 
* Niveau 1 : Uniquement la version short du 3ème azimut est transmis
* Niveau 2 : Les trois azimuts sont transmis en short
* Niveau 3 : Les trois azimuts sont transmis intégralement