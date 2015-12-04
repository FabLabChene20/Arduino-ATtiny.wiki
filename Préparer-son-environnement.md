Nous allons désormais utiliser une carte Arduino et son IDE afin d'envoyer nos instructions à l'ATtiny85.  
En effet, il est nécessaire d'avoir un programmateur pour 
Les cartes Arduino ont à cet effet un système de [programmation in-situ](https://fr.wikipedia.org/wiki/Programmation_in-situ) (_In-system programming_ (ISP) ou _In-Circuit Serial Programming_ (ICSP)).
https://en.wikipedia.org/wiki/In-system_programming
L'IDE Arduino, dans sa version original tel qu'il est livré sur la page de téléchargement officiel, ne prend cependant pas en compte notre type de microcontrôleurs.

La démarche pour programmer l'ATtiny85 est la suivante : 
- En amont, à partir d'un Arduino (Uno, Yún... ou autres modèles ferons parfaitement l'affaire), prototyper le circuit en suivant ce modèle et changer le programme à sa convenance.    
_TODO schéma + lien ino_ 
- Une fois que votre circuit est opérationnel, il va falloir télécharger un core pour que les ATtinys puissent être pris en charge dans l'IDE Arduino.    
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