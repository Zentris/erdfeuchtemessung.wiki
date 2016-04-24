## Datenbank

Als Datenbank wird eine **MySQL** DB auf einem **RaspberryPi** unter **Debian** verwendet.
_Die Einrichtung eines RaspberryPi als auch die Installation der Datenbank-SW sind nicht Bestandteil dieser Beschreibung - es gibt ausreichend Anleitungen im Netz._

Andere Datenbanken (SQLight, PostGres) sind natürlich ebenfalls möglich. In diesem Fall muss der DB-Connector in den php-Scripten entprechend angepasst werden.

Die **Struktur der Datenbank** ist in [[https://github.com/Zentris/erdfeuchtemessung/blob/master/datastore/ESPLogger.sql]] hinterlegt.

Ich habe die spezifischen IPs und Zugangsdaten aus dem DB-Strukturdump absichtlich nicht entfernt, um einen Eindruck zu geben, was da eingetragen werden muß.

Die Datenbank heißt bei mir (aus 'historischen' Gründen) "******ESPLogger******".
Entsprechende Zugangsberechtigungen (lokal/lokales Netzwerk) müssen vor der Verwendung eingerichtet werden.

