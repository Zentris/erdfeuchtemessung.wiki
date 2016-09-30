## Kapazitiver Sensor
Der Kapazitive Sensor besteht aus dem eigendlichen **Kondensator** und der **Schwingschaltung**.

* **Die Ausführung des Kondensators ist zur Zeit in Entwicklung und auf gesonderte Wiki-Seiten ausgelagert (siehe auch rechte Seitenleiste)**

Die Kondensatoren bilden das frequenzbestimmende Bauelement eine der beiden folgenden Schaltungsvorschläge:

### Schaltung 1 "Schmidt-Trigger-Schaltung":
![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/SMSchaltungErdfeuchte.png)

Dieser Sensor besteht aus 3 hintereinander geschalteten Schmitt-Triggern, welche mit einem Kondensator, welcher als Messkondensator ausgeführt ist, rückgekoppelt ist. Wichtig dabei ist (falls ihr andere Schmitt-Trigger ICs einsetzt), dass diese **invertierend** arbeiten müssen, nur so funktioniert die Schaltung.

Die Schwingfrequenz (Rechteck mit einem Tastverhältnis von ca. 50%) bestimmend ist die Kapazität des Messkondensators und der Widerstand R2. 
Der Widerstand R1 dient nur dem Schutz das Gatters vor Kurzschluss.

Mit R2=100kOhm und einem C von ca. 20pF wird eine Frequenz von ca. 350kHz erreicht.

Da diese Originalbestückung für das verwendete Flankenzählverfahren mit dem hier verwendeten ESP8266 zu hoch ist, sollte R2 auf ca. 200-250kOhm erhöht werden. 

**Es wird inzwischen ein Bausatz ("Giess-o-mat") mit dieser Schaltung im folgenden Shop (http://www.ramser-elektro.at/shop/bausaetze-und-platinen/giess-o-mat-sensor-bausatz/) angeboten, mit dem man erste Versuche machen kann.**

***

### Schaltung 2 "NE555 - Schaltung"
![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/NE555-ASM.png)

Das Bild zeigt die Grundschaltung des NE 555 als astabilen Multivibrator. 

Als Messkondensator dient wieder C1.

Die Pulsdauer (Zeitdauer der Aufladung von C1) am Ausgang beträgt t1 = 0,69 x (R1 + R2) x C1, die Pausendauer (Zeitdauer der Entladung von C1 über Pin 7) beträgt t2 = 0,69 x R2 x C1. In dieser Grundschaltung ist also t1 immer größer als t2. Die Frequenz des AMV ist f = 1/(t1 + t2) = 1,44/((R1 + 2R2) x C1).

Anmerkung: Diese Schaltung wurde durch den Autor nicht getestet.