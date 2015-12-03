![AAT](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/Arduino-ATtiny/arduinoattiny.png "Arduino ATtiny")  
**Programmer les microcontrôleurs de la gamme Atmel tinyAVR à partir d'Arduino**  

Les microcontrôleurs de la gamme [Atmel tinyAVR](http://www.atmel.com/products/microcontrollers/avr/tinyavr.aspx) sont des composants programmables adaptés pour exécuter les instructions d'un sketch Arduino et se substituer à la carte de développement une fois celui-ci terminé.  
Leur avantage est d'être petits, peu coûteux, relativement simple à utiliser et peu gourmands en énergie !  

Parfait donc si votre projet ne requiert que quelques entrées/sorties et que votre programme reste relativement léger.  
La seule contrainte étant effectivement - comparé à une carte Arduino - une limitation dans le nombre de pins disponibles, ainsi qu'une mémoire vive/morte réduite et l'absence du hardware permettant la liaison série.  

Pour comparaison avec l'exemple d'un Arduino UNO:  

_Propriétés/Composants_  | Arduino UNO ([ATmega328P](http://www.atmel.com/devices/ATTINY45.aspx)) | [ATtiny45](http://www.atmel.com/devices/ATTINY45.aspx) | [ATtiny85](http://www.atmel.com/devices/ATTINY85.aspx) | [ATtiny44](http://www.atmel.com/devices/ATTINY44.aspx) | [ATtiny84](http://www.atmel.com/devices/ATTINY84.aspx)
------------------------ | ----------- | -------- | -------- | -------- | --------
**Nombre de pattes**     | 28          | 8        | 8        | 14       | 14      
**I/O max**              | 26          | 6        | 6        | 12       | 12         
**PWM**                  | 6           | 3        | 3        | 3        | 3 
**CPU**                  | 8-bit AVR   | 8-bit AVR| 8-bit AVR| 8-bit AVR| 8-bit AVR
**Fréquences de calcul** | 16 MHz (quartz interne) | 1 ou 8 MHz (oscillateur interne) / max 20 MHz (oscillateur externe) | 1 ou 8 MHz (oscillateur interne) / max  20 MHz (oscillateur externe) | 1 ou 8 MHz (oscillateur interne) / max  20 MHz (oscillateur externe) | 1 ou 8 MHz (oscillateur interne) / max  20 MHz (oscillateur externe)
**Mémoire flash**        | 32kB        | 4kB      | 8kB      | 4kB      | 8kB     
**Taille SRAM**          | 2kB         | 0.25kB   | 0.5kB    | 0.25kB   | 0.5kB  
**Taille EEPROM**        | 1kB         | 256b     | 512b     | 256b     | 512b                       


Les ATtiny45/85 correspondent donc aux besoins de petits projets d'électronique embarquée, où la taille d'un circuit avec une board Arduino doit être minimisée (exemple avec notre [FabLamp](https://github.com/FabLabChene20/FabLamp/wiki)).

Ce petit guide détaille les différentes étapes pour programmer ces microcontrôleurs à partir d'une platine [Arduino](https://www.arduino.cc/) et de son [IDE](https://www.arduino.cc/en/Main/Software).    
L'exemple décrit utilise un [ATtiny85](http://www.atmel.com/devices/attiny85.aspx).

### Sommaire
* [Matériel et montage de base](https://github.com/FabLabChene20/Arduino-ATtiny/wiki/Mat%C3%A9riel-et-montage-de-base)
* [Préparer son environnement](https://github.com/FabLabChene20/Arduino-ATtiny/wiki/Pr%C3%A9parer-son-environnement)
* [Programmer le microcontrôleur](https://github.com/FabLabChene20/Arduino-ATtiny/wiki/Programmer-le-microcontr%C3%B4leur)
* [+ Infos sur les derniers essais](https://github.com/FabLabChene20/Arduino-ATtiny/blob/master/infos.md)

### Liens et références
* ATtiny support for the Arduino software > https://github.com/damellis/attiny/ + https://code.google.com/p/arduino-tiny/
* PWM Output > http://thegaragelab.com/pwm-output-on-the-attiny85/ + http://www.technoblogy.com/show?LE0