## Datendarstellung

Die Darstellung der Daten ist bisher noch recht rudimentär realisiert.

[[Dazu wird ein php-Script|https://github.com/Zentris/erdfeuchtemessung/blob/master/webinterface/benjamin.php]] verwendet, welches die MySQL-DB kontaktiert und eine konfigurierbare Menge an Messpunkten abruft und darstellt.

Zur Darstellung wird das [[Google-Chart-API|https://developers.google.com/chart/]] verwendet, es ist also ein Internetzugang notwendig. 
Weiterhin muss Java-Script zugelassen sein.

Die aktuelle Realisierung stellt 2 Kurven dar, da ich 2 Sensoren an den ESP angeschlossen habe. 