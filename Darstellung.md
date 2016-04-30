## Datendarstellung

Die Darstellung der Daten ist bisher noch recht rudimentär realisiert.

[[Dazu wird ein php-Script|https://github.com/Zentris/erdfeuchtemessung/blob/master/webinterface/benjamin.php]] verwendet, welches die MySQL-DB kontaktiert und eine konfigurierbare Menge an Messpunkten abruft und darstellt.

Zur Darstellung wird das [[Google-Chart-API|https://developers.google.com/chart/]] verwendet, es ist also ein Internetzugang notwendig. 
Weiterhin muss Java-Script zugelassen sein.

Die aktuelle Realisierung stellt 2 Kurven dar, da ich 2 Sensoren an den ESP angeschlossen habe. 

#### Aktuelle Messung (Stand 30.04.16)
Damit man mal sieht, wie das ganze aktuelle reagiert, sende ich die Messdaten zur Zeit zusätzlich zu einem Webserver. Die beschriebene Datenbank und die Speicher und Web-Scripte laufen dort alle so, wie hier beschrieben.

##### Benjamin
Der 1. Sensor steckt derzeit in einem Topf mit einer Birkenfeige (Ficus benjamina) - daher der Name :-)

![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/IMG_0287_web.JPG)

Der 2. Sensor ist ein (Langzeit-)Experiment, welches das Verhalten eines Sensors in einem Wasserglas aufzeichnet.

Das rudimentäre Script erlaubt interaktiv eine Darstellung der letzten n Werte + Autoaktualisierung
##### [[Link ==> Web-View Benjamin's Erdfeuchte|http://bewaesserung.zentris.net/benjamin.php]]

##### Zur Beachtung bzgl. der Werte: 
Bei der Messung kam es vor (und wird wieder vorkommen), dass die kontinuierliche Messung unterbrochen wurde (mal hatte ich die Stromversorgung (aus Versehen) abgeschaltet, mal brauchte ich den ESP kurzzeitig für etwas anderes  oder aber ich habe an der Programmierung gearbeitet). 

**Der Sensor ist jedoch die ganze Zeit im Topf und wird nicht verändert.**

