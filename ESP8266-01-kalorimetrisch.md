#### Schaltung des Erdfeuchtemessers mit kalorimetrischem Sensor

Im Bild ist im oberen Teil die ESP8266-01 Ansteuerung zu sehen (hier komplett mit seriellem Programmierinterface und Spannungsstabilisierung per Step-Down-Regler.

Im unteren Teil des Bildes (umstricheltes Rechteck) ist die Sensorbeschaltung zu sehen.

**Anmerkung:**

Wenn als Schalt-MOSFET ein p-Typ verwendet wird, kann der Lastwiderstand gegen GRN geschaltet werden und es reichen 4 Leitungen zum Sensor (hab derzeit jedoch nur n-Typen, deshalb die etwas suboptimale Ausführung).

**Ergänzung am 07.05.2016**

Der MOSFET wird jetzt über einen Transistor getrieben (damit der MOSFET voll durchschaltet und die Gate-Umladeströme vom Eingang des ESP ferngehalten werden). Dadurch kehrt sich die Schaltlogik um. Änderungen werden im Code dann entsprechend vorgenommen und vermerkt.

**Vorsicht!**
**Die Schaltung ist derzeit in Entwickung!!!**

---
Schaltplan ist (im Original) zu finden unter: https://github.com/Zentris/erdfeuchtemessung/blob/master/media/ESP8266-01_thermo_1.png

![](https://github.com/Zentris/erdfeuchtemessung/blob/master/media/ESP8266-01_thermo_1.png)

