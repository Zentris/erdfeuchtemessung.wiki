### Messwandler (kapazitive Messung)

Als Messwandler wird die Schaltung bezeichnet, welche aus einer sich ändernden Kondensatorkapazität eine sich ändernde Frequenz herstellt. Allgemein ist das nichts anderses als eine Oszillatorschaltung. 

Zum Einsatz kommen derzeit 2 verschiedene Ansätze:

####Schaltung aus dem Giess-o-mat
![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/SMSchaltungErdfeuchte.png)

Es werden rückgekoppelte Schmitt-Trigger verwendet (SMD-Baustein), dessen frequenzbestimmende Bauteile der Kondensator selbst (grüne Flächen) und der Widerstand R2 (hier 100k) sind.

Die Grundschaltung aus dem Giess-o-mat schwingt mit etwa 350kHz, was für den ESP8266 zu viel ist (Absturz/Core dump). Eine Erhöhung von R2 auf ca. 330k lässt die Frequenz auf 80-120kHz (Sensor/Sensorbeschichtungsabhängig) fallen. Noch besser (zumindest in der Erprobungsphase) ist der Einsatz eines SMD-Einstellpotentiometer, womit man eine "Trockenfrequenz" von ca. 100kHz einstellt.
 

####Schaltung mit einem NE555
Ich selbst habe keinen Qszillator mit einem NE555 aufgebaut, hier kann die [[Schaltung und Dimensionierung|http://www.kreatives-chaos.com/artikel/ne555-grundschaltungen]] entnommen werden.

Ich würde von einer Kapazität des Messkondensators von 10..100pF ausgehen, die (Trocken-)Frequenz sollte (wenn ein ESP8266 als Messrechner eingesetzt wird so wie hier beschrieben) bei max. 125kHz liegen. 