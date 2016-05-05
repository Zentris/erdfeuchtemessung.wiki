## Kapazitiver Sensor

Der Kapazitive Sensor besteht aus dem eigendlichen Kondensator und der Schwingschaltung.
Zuerst sollen 2 mögliche Schaltungsvorschläge gezeigt werden:

##### Schaltung 1 "Schmidt-Trigger-Schaltung":
![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/SMSchaltungErdfeuchte.png)

##### Funktion:
Dieser Sensor besteht aus 3 hintereinander geschalteten Schmitt-Triggern, welche mit einem Kondensator, welcher als Messkondensator ausgeführt ist, rückgekoppelt ist.

Die Schwingfrequenz (Rechteck mit einem Tastverhältnis von ca. 50%) bestimmend ist die Kapazität des Messkondensators und der Widerstand R2. 
Der Widerstand R1 dient nur dem Schutz das Gatters vor Kurzschluss.

Mit R2=100kOhm und einem C von ca. 20pF wird eine Frequenz von ca. 350kHz erreicht.

##### Schaltung 2 "NE555 - Schaltung"
