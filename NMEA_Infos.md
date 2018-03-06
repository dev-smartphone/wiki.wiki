# C'est quoi une trame NMEA ?
## Structure
Chaque trame NMEA 0183 doit commencer par le caractère $ (ou par ! pour l’AIS) suivi du type d’émetteur dont voici les principaux :
* AI = AIS
* AG = Pilote automatique ( cas général ) ou AP = Pilote automatique ( magnétique)
* CC = Ordinateur
* CS = Communication par satellite
* CV = Radio téléphone VHF
* EC = Cartographie électronique et système d'information
* EP = Balise de position de détresse
* GP = GPS
* HC = Compas
* II = Instrument intégré
* IN = Instrument de navigation intégré
* RA =Radar
* SD = Sondeur
* TR = Système de positionnement
* VW = Capteur de vitesse mécanique
* ZC = Chronomètre

Les 3 caractères suivants représentent un code mnémonique du type de phrase nmea lié au type d’émetteur ([détail des codes](http://www.catb.org/gpsd/NMEA.html)) suivi d’un ensemble de valeurs relatives à cette mesure séparée par des virgules.
_[Plus d'infos](http://yvesc0610.free.fr/nmea/NMEA_LOGICIELS.html#Le_protocole_NMEA_quoi)_
 
# Quelques librairies pour parser les trames NMEA

## Android
**JAVA**
* [petr-s/android-nmea-parser](https://github.com/petr-s/android-nmea-parser) Semble correcte pour l'utiliser telle quelle.
* [sipke/android-nmea](https://github.com/sipke/android-nmea) Semble moins complète que la première, à voir.

## iOS
**Objective-C**<br>
_Il semblerai qu'il n'y ait pas beaucoup de librairie pour iOS_

* [fguchelaar/FGNmeaKit](https://github.com/fguchelaar/FGNmeaKit) Plutôt incomplète d'après le créateur, à tester.

## Les deux (idéal)
**C**<br>
_NDK/Objective-**C**_
* [jacketizer/libnmea](https://github.com/jacketizer/libnmea)
* [kosma/minmea](https://github.com/kosma/minmea) Supporte plus de phrases
