### Prérequis
Pour suivre les étapes de ce guide, vous devez avoir à votre disposition :
- Une machine tournant sur Linux, Windows ou OSX avec l'IDE d'Arduino installé (v1.6.6 dans l'exemple)
- Une carte Arduino. Avec de petites nuances, UNO, Leornardo ou Yún feront parfaitement l'affaire (Leonardo dans l'exemple)
- Une petite breadboard
- Une LED
- Un porte-pile (2x1.5V ou une alimentation équivalente)
- Quelques jumpers
- Un microcontrôleur Atmel bien sûr ! (ATtiny85 dans l'exemple)

### Un 'Blink' pour l'ATtiny
En amont, il convient toujours de prototyper son circuit électronique sur Arduino afin qu'il soit opérationnel.  
Pour cet exemple, pas besoin de faire très compliqué. Le fameux clignotement de LED dans l'exemple '[Blink](https://www.arduino.cc/en/Tutorial/Blink)' d'Arduino nous conviendra.  

Côté circuit on a donc :  
TODO fritzing  
Et pour le programme :  
TODO ino

**_Note:_** _Afin de ne pas s'embrouiller et de valider la suite de ce guide, nous restons sur cet exemple simple qui n'utilisera ensuite qu'une pin du microcontrôleur.  
Vous pouvez également construire l'électronique de ce [projet de lampe](https://github.com/FabLabChene20/FabLamp/wiki), guère plus complexe à aborder, mais utilisant plus d'I/O pour faire varier une LED RGB selon la valeur retournée par un potentiomètre (intéressant notamment pour l'utilisation de 3 [PWM](https://fr.wikipedia.org/wiki/Modulation_de_largeur_d%27impulsion) sur l'ATtiny85)._   

Notre circuit fonctionne, il va maintenant falloir le transposer sur l'ATtiny...