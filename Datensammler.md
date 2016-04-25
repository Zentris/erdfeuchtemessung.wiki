## Datensammlerscript / REST-Interface
Alle anfallenden Daten werden zentral in einer Datenbank (DB) gesammelt. Diese DB kann auf irgendeinem Rechner im lokalen LAN laufen, ich habe dafür einen RaspberryPI mit Debian und einer LAMP-Installation gewählt.
Ebenfalls wäre es möglich die Datensammlung auf einem Webserver zu hosten (z.B. bei einem Webhoster).

Die Übertragung der Messdaten vom Datenerfasser (ESP8266) erfolgt per WLAN über ein HTTP-REST-Interface per HTTP-GET Befehl. Das REST-Interface vermeidet Port- und Socketprobleme, falls der Datensammelrechner in einem anderen Netzwerk steht oder sogar im Internet gehostet wird: Port 80 und http(s) gehen (fast) immer.

Das eigendliche Target-Script (php) ist unter [[https://github.com/Zentris/erdfeuchtemessung/blob/master/webinterface/upd_feuchte.php]] zu sehen.


Das Script stellt den aktuellen (funktionstüchtigen) Stand meines REST-IF dar, welches successive weiter entwickelt wird.
