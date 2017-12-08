## MAX31865 RTD-Digtal-Wandler an LoPy
### MAX31865
Die integrierte Schaltung MAX31865.pdf wandelt ein Widerstandsverhältnis in einen 15bit Digitalwert. Die Schaltung ist besonders für die Auswertung von PT100 und PT1000 Elementen geeignet.  
[Datenblatt MAX31865](https://github.com/htlb-atk/schilf-iot-MAX31865/files/1536722/MAX31865.pdf)

### Adafruit Interface Board
Wir verwenden das Interface Board "Adafruit PT100 RTD Temperature Sensor Amplifier - MAX31865". Das Board ist unter anderem mit einem MAX31865 und einem Referenzwiderstand mit 430 Ohm bestückt.
![adafruit_products_max31865_pinouts](https://user-images.githubusercontent.com/26598013/33689448-c69140f0-dadf-11e7-9362-1ff5858df823.jpg)

[adafruit-max31865-rtd-pt100-amplifier.pdf](https://github.com/htlb-atk/schilf-iot-MAX31865/files/1536759/adafruit-max31865-rtd-pt100-amplifier.pdf)  
Die Kommunikation mit dem LoPy erfolgt über [SPI-Bus Interface](https://github.com/htlb-atk/schilf-iot-MAX31865/wiki/SPI-Bus).

### Verdrahtung LoPy - MAX31865 Interface Board
Die Verdrahtung ist im folgenden Diagramm dargestellt.  

![verdrahtung lopy max31865](https://user-images.githubusercontent.com/26598013/33689652-9655e638-dae0-11e7-8c16-e2be4211efdc.png)

[Verdrahtung LoPy MAX31865.pdf](https://github.com/htlb-atk/schilf-iot-MAX31865/files/1537006/Verdrahtung.LoPy.MAX31865.pdf)

[[/images/Verdrahtung_LoPy_MAX31865.png|Verdrahtung LoPy]] 
