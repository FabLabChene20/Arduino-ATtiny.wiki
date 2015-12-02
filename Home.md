![AAT](https://github.com/FabLabChene20/fablabchene20.github.io/blob/master/images/Arduino-ATtiny/arduinoattiny.png "Arduino ATtiny")  
**Programmer les microcontrôleurs de la gamme Atmel tinyAVR à partir d'Arduino**  

Les microcontrôleurs de la gamme [Atmel tinyAVR](http://www.atmel.com/products/microcontrollers/avr/tinyavr.aspx) sont des composants programmables adaptés pour exécuter les instructions d'un sketch Arduino et remplacer sa carte.  
Leur avantage est d'être petits, peu coûteux et relativement simple à utiliser !  
Parfait donc si votre projet ne requiert que quelques entrées/sorties et que votre programme reste relativement léger.  
La seule contrainte étant effectivement - comparé à une carte Arduino - une limitation dans le nombre de pins disponibles, ainsi qu'une mémoire flash/mémoire vive plus réduite.  

Pour comparaison avec l'exemple d'un Arduino UNO:  

_Propriétés/Composants_  | Arduino UNO (ATmega328P) | ATtiny45 | ATtiny85 | ATtiny44 | ATtiny84
------------------------ | ----------- | -------- | -------- | -------- | --------
**Nombre de pattes**     | 28          | 8        | 8        | 14       | 14      
**I/O max**              | 26          | 6        | 6        | 12       | 12         
**PWM Digital I/O**      | 6           | 3        | 3        | 3        | 3 
**CPU**                  | 8-bit AVR   | 8-bit AVR| 8-bit AVR| 8-bit AVR| 8-bit AVR
**Fréquences de calcul** | 16 MHz (quartz interne) | 1 ou 8 MHz (oscillateur interne) / max 20 MHz (oscillateur externe) | 1 ou 8 MHz (oscillateur interne) / max  20 MHz (oscillateur externe) | 1 ou 8 MHz (oscillateur interne) / max  20 MHz (oscillateur externe) | 1 ou 8 MHz (oscillateur interne) / max  20 MHz (oscillateur externe)
**Mémoire flash**        | 32kB        | 4kB      | 8kB      | 4kB      | 8kB     
**Taille SRAM**          | 2kB         | 0.25kB   | 0.5kB    | 0.25kB   | 0.5kB  
**Taille EEPROM**        | 1kB         | 256b     | 512b     | 256b     | 512b                       

Les ATtiny85/45 sont presque similaires (8 pattes chacuns, le 85 dispose juste du double 



The ATtiny45 and ATtiny85 have eight legs and are almost identical, except that the ATtiny85 has twice the memory of the ATtiny45 and can therefore hold more complex programs. The ATtiny44 and ATtiny84 have 14-legs and more inputs and outputs. Thanks to Mark Sproul for his work on making the Arduino core portable across processors.

ATtiny45/85 vs. an Arduino Board

The ATtiny45 or 85 is a great option for running simple Arduino programs: it’s small, cheap and relatively easy to use. It does, however, have some limitations relative to the ATmega328P on an Arduino Uno. There are fewer pins, meaning you can’t connect as many components. There’s less flash memory (4KB or 8KB instead of 32KB), meaning your programs can’t be as big. There’s less RAM (256 or 512 bytes instead of 2KB), meaning you can’t store as much data. 

In short, then, if your project requires only a few simple inputs and/or outputs, you’re probably fine using an ATtiny. If you’re trying to hook up more components or do more complex communication or data processing, though, you’re probably better off with something like the ATmega328P on an Arduino Uno. If you want something smaller and cheaper than a full Arduino board, you might try using an ATmega328P on a breadboard instead.

Ce petit guide détaille les différentes étapes pour programmer ces microcontrôleurs à partir d'une platine [Arduino](https://www.arduino.cc/) et de son [IDE](https://www.arduino.cc/en/Main/Software).    
L'exemple utilise un [ATtiny85](http://www.atmel.com/devices/attiny85.aspx).

### Sommaire
* [Le matériel](https://github.com/FabLabChene20/Arduino-ATtiny/wiki/Le-mat%C3%A9riel)
* [Préparer son environnement](https://github.com/FabLabChene20/Arduino-ATtiny/wiki/Pr%C3%A9parer-son-environnement)
* [Programmer le microcontrôleur](https://github.com/FabLabChene20/Arduino-ATtiny/wiki/Programmer-le-microcontr%C3%B4leur)
* [+ Infos sur les derniers essais](https://github.com/FabLabChene20/Arduino-ATtiny/blob/master/infos.md)