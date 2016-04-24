## Sensor(en)

Als Sensor wird der Teil der Messstrecke bezeichnet, welcher sich im direkten Kontakt mit dem Medium (hier die zu messende) Erde befindet.

Wie im dem entsprechenten Thread im [[RaspberryPi-Forum|http://www.forum-raspberrypi.de/Thread-erdfeuchte-bewaesserung]] nachzulesen, gibt es unterschiedliche Methoden, die Erdfeuchte zu bestimmen, wobei es uns primär nur um eine quantitative/relative Bestimmung geht (nass/feucht/trocken-Punkte).

Bisher wurden die folgenden Sensortypen untersucht:

##### 1. galvanische Sensoren
![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/Feuchtesensor_galvanisch.jpg)

> Diese Sensoren arbeiten auf dem Prinzip der Widerstands- bzw. Leitfähigkeitsmessung des Mediums: Die Erde mit dem darin enthaltenen Wasser und den Salzen hat eine um so bessere Leitfähigkeit (geringeren Widerstand), je mehr Wasser sie enthält.

> Dazu werde (mindestens) 2 Elektroden in den Erdboden gegeben der aktuelle Widerstand bestimmt. Die Messung kann mit Gleich- bzw. Wechselstrom (niedriger Frequenz) vorgenommen werden.

> Der fließende Strom führt an der Oberfläche der Elektroden zu elektrochemischen Reaktionen mit dem Wasser und den in in der Erde enthaltenen Salzen. Elektroden aus relativ _unedlen_ (im Sinne der elektrochchemischen Spannungsreihe) Metallen lösen sich mit der Zeit auf bzw. bilden Salzkrusten an ihren Oberfläche. Edlere Metalle und Materialien (z.B. Elektroden aus Graphit) erfahren mit der Zeit eine Passivierung (Bildung einer isolierende Grenzschicht). 

> Für **Demonstrationszwecke** und **kurzzeitigem Einsatz** ist dieser Sensortyp **geeignet** (In der Makerszene wird dieser Sensortyp sehr häufig eingesetzt), die elektrochemischen Effekt führen jedoch zu einer s**chlechte Langzeitstabilität und Wiederholgenauigkeit der Messungen**. 


---
##### 2. kapazitive Sensoren
#####3. kalorimetrische Sensoren

Der Hauptfokus liegt auf dem Sensortyp 2) - kapazitive Sensoren.