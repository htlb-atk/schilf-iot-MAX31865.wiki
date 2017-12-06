### Eigenschaften (siehe auch [SPI Bus](https://de.wikipedia.org/wiki/Serial_Peripheral_Interface))

* Drei gemeinsame Leitungen, an denen jeder Teilnehmer angeschlossen ist 
```
    SCLK (Serial Clock) auch SCK, wird vom Master zur Synchronisation ausgegeben
    MOSI (Master Output, Slave Input) oder SIMO (Slave Input, Master Output)
    MISO (Master Input, Slave Output) oder SOMI (Slave Output, Master Input)
```
* Die Datenleitungen werden manchmal auch 
```
    SDO (Serial Data Out) und 
    SDI (Serial Data In) genannt. 
```
        Hier muss MISO mit SDO und MOSI mit SDI verbunden werden.

* Eine oder mehrere mit logisch-''0'' aktive Chip-Select-Leitungen, welche alle vom Master gesteuert werden und von denen je eine Leitung pro Slave vorgesehen ist. Diese Leitungen werden beispielsweise mit C̅S̅ (Chip Select) bezeichnet.

* Vollduplexfähig
* Viele Einstellmöglichkeiten, wie
  * mit welcher Taktflanke ausgegeben oder eingelesen wird
  * Wortlänge
  * Übertragung: MSB oder LSB zuerst
* Unterschiedliche Taktfrequenzen bis in den MHz-Bereich sind zulässig.

Viele Einstellungsmöglichkeiten sind unter anderem deshalb erforderlich, weil die Spezifikation für den SPI-Bus in vielen Eigenschaften nicht festgelegt ist, wodurch verschiedene, zueinander inkompatible Geräte existieren. Häufig ist beispielsweise für jedes angeschlossene IC eine eigene Konfiguration des steuernden Mikrocontrollers (Master des SPI-Bus) erforderlich.