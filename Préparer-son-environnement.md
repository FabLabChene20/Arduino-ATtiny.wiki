Nous allons désormais utiliser une carte Arduino et son IDE afin d'envoyer nos instructions à l'ATtiny85.  
En effet, il est nécessaire d'avoir un programmateur pour réaliser cette opération. 
Les cartes Arduino ont à cet effet un système de [programmation in-situ](https://fr.wikipedia.org/wiki/Programmation_in-situ) (_In-system programming_ (ISP) ou _In-Circuit Serial Programming_ (ICSP)).
https://en.wikipedia.org/wiki/In-system_programming
L'IDE Arduino, dans sa version téléchargeable sur arduino.cc, ne prend pas en compte les ATtinyXX, il faudra charger une librairie supplémentaire.

La démarche pour programmer l'ATtiny85 est la suivante : 
- On prototype à partir d'une carte de développement Arduino (Uno, Leonardo, Yun pour mettre au point le sketch) vous pouvez vous inspirer de celui que nous mettons à votre disposition.    
_TODO schéma + lien ino_ 
- Une fois votre croquis opérationnel pour l'Arduino, il faudra l'éditer en fonction des broches que vous voudrez utiliser sur l'ATtiny et qui n'ont pas le même nom que sur la carte de développement. Il va falloir aussi télécharger un core pour que les ATtinys puissent être pris en charge dans l'IDE Arduino.    
_TODO lien + phase installation + path_   
On obtient ainsi au côté des dossiers ```arduino``` et ```tools``` déjà existants : ```Arduino/hardware/attiny```    
Exemple sous **Windows** : ```C:\Program Files (x86)\Arduino\hardware\attiny```          
Exemple sous **Linux** : ```/opt/arduino-1.0.5/Arduino/hardware/attiny```            
_**Note:**_ Vous pouvez aussi installer le core de manière plus 'temporaire' en créant un dossier ```hardware``` dans votre dossier de croquis Arduino (son chemin est indiqué dans ```Fichier > Préférences > Emplacement du carnet de croquis```). Il suffit ensuite, de la même manière que précédemment, de déziper le contenu dans le dossier fraîchement créé.    
On obtient : ```Documents/Arduino/hardware/attiny```
- Relancer votre IDE. Si l'étape précédente s'est bien déroulée, dans le menu ```Outils > Type de carte```, vous devriez désormais pouvoir choisir les ATtinys.    
_TODO screen_
- Il faut ensuite procéder au branchement des pins de l'ATtiny avec l'interface ICSP de l'Arduino.    
_TODO schéma montage_     
- L'étape suivante va consister à utiliser l'Arduino comme programmateur