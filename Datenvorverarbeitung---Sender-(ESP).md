## Datenvorverarbeitung + Sender

Als "Kontroller vor Ort" habe ich mich für den ESP8266-01/12E (ESP) entschieden:
* sehr klein
* WLAN eingebaut
* mit der Arduino-IDE programmierbar
* sehr billig
* deep-sleep möglich (nur ESP8266-12(E))

##### Schaltung
![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/ESP8266-01_kapazitiv_1.png)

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
* Der Returnwert des Get-Requests wird ausgewertet: Enthält er ein bestimmtes Token, so wird der damit getaggte Wert (in ms) als nächstes Messintervall interpretiert.
* Optional kann der Wert an Cloud-Dienste wie z.B. Thingspeak versendet werden (Beispiel im Code).
* Danach wird anhand der Laufzeit der Messung und dem aktuelle Messintervall die noch verbleibende Zeit bis zur  nächsten Messung errechnet und diese Zeit der Chip "schlafen" gelegt.

##### Einschränkungen / offene Punkte
* Stromverbrauch: 
Der ESP8266-01 benötigt (bei 3,3V) im Leerlauf ca. 60-80mA. Ist die WLAN-Sendestufe aktiv, entstehen Stromspitze von über 350mA - auf eine entsprechende C-Blockung der Versorgungsspannung muss geachtet werden.
* 'über alles' verbraucht der ESP8266-01 somit ca. 0,5Wh. Ein Batterie/Akkubetrieb ist damit nur über wenige Tage möglich. Ich versorge die Schaltung per Kabel mit Strom (5-24V + stepDown-Wandler).
* Der ESP8266 lässt sich grundsätzlich in einen "deep-Sleep" Modus versetzen, beim -01 Modell ist der für diese Funktion notwendige Pin jedoch nicht auf die Stiftleiste gezogen. Der Pin müsste direkt an den Chip angelötet werden... 
* Der ESP8266-12 kann ohne Problem in den deep-sleep Mode versetzt werden. In diesem Mode nimmt er (bei mir) ca. 18uA auf. Für den Gesamtverbrauch sollte auf jeden Fall auf einen Step-down-Regler mit geringst möglichsten Ruhestrom geachtet werden, ansonsten wird der Akku (fast nur) vom Spannungsregler "aufgefressen"... (Der oben in der Schaltung verwendete Pololu-Regler ist dafür **nicht** optimal!!)



 