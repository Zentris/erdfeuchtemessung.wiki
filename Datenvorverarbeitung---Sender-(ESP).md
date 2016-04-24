## Datenvorverarbeitung + Sender

Als "Kontroller vor Ort" habe ich mich für den ESP8266-01 (ESP) entschieden:
* sehr klein
* WLAN eingebaut
* mit der Arduino-IDE programmierbar
* sehr billig

##### Schaltung
@todo: Schaltung folgt

##### Programmablauf
[[Das auf dem ESP laufende Programm|https://github.com/Zentris/erdfeuchtemessung/blob/master/sensor/ESP8266/ESP_Erdfeuchtesensor.ino]] macht folgendes:
* Initialisierung der WLAN Schnittstelle
* Kontakt zum vorgegebenen NTP-Server aufnehmen und die aktuelle Zeit/Datum holen
* Eine GPIO-Port konfigurieren als Interrupteingang (aufsteigende Flanke)
* Interrupt scharf machen für eine bestimmte Messzeit (1000ms)
* Die Interrupt-Routine, welche für jede aufsteigende Signalflanke aufgerufen wird, zählt einen Counter hoch.
* Nach Ende der Messzeit wird der Zähler ausgelesen und als Frequenzwert interpretiert.
* Diese Messung wird 10-mal durchgeführt, die Werte in eine Liste gespeichert.
* Nach der Messung wird die Liste sortiert und der Durchschnitt über die "mittleren" 5 Werte gebildet (kombinierte Median/Mittelwertberechnung).
* Der erhaltenen Wert stellt den Endmesswert dar, dieser wird nun per HTTP-GET-Request an den Datensammler gesendet.
* Der Returnwert des Get-Requests wird ausgewertet: Enthält er ein bestimmtes Token, so wird dieser damit getaggte Wert (in ms) als nächstes Messintervall interpretiert.
* Optional kann der Wert an Cloud-Dienste wie z.B. Thingsspeak versendet werden (Beispiel im Code).
* Danach wird anhand der Laufzeit der Messung und dem aktuelle Messintervall die noch verbleibende Zeit bis zur  nächsten Messung errechnet und diese Zeit der Chip "schlafen" gelegt.

##### Einschränkungen / offene Punkte




 