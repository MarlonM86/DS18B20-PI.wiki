# Anleitung zum Aufbau der Temperatur-Messstation

Wir brauchen jetzt:
 * das Breadboard
 * den Raspberry Pi
 * ein paar Verbindungskabel
 * drei Jumper-Kabel
 * den 4,7kOhm Widerstand
 * den Temperatursensor (DS18B20)

Am Ende, sollte das dann so aussehen:

![Aufbau-DS18B20](https://www.sivakids.de/wp-content/uploads/2021/06/raspberry-pi-temperatursensor-aufbau-schaltung.jpg "Aufbau-Zeichnung")

_Quelle (Zeichnung): [Hier ...](https://www.sivakids.de/raspberry-pi-temperatursensor/)_

## Aufbau:

Der Sensor muss mit der flachen Seite zu dir schauen, so wie auf der Zeichung zu erkennen.

Der rechte Anschluss des Temperatursensors wird mit einem **3,3 Volt-Pin** der GPIO verbunden (rotes Kabel). Hierfür nehmen wir **Pin 1**.

Der GND-Anschluss (braunes Kabel) wird mit einem **GND-Anschluss** der GPIO verbunden (**Pin 6**).

Das Kabel **Data **verbindest Du mit **Pin 7** des Raspis. Denn über diesen Anschluss werden die Messwerte später ausgelesen (graues Kabel).

Schließlich wird noch der 4,7K Ohm-Widerstand als Pull-Up-Widerstand zwischen dem rechten und dem mittleren Anschluss des Sensors platziert.

_Quelle (Aufbau): [Hier ...](https://www.sivakids.de/raspberry-pi-temperatursensor/)_


Falls Hilfe beim verbinden der Pins benötigt wird, könnte das hier helfen:
![GPIO-Pinout](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2023/03/Raspberry-Pi-Pinout-Random-Nerd-Tutorials.png?resize=1024%2C576&quality=100&strip=all&ssl=1 "GPIO-Pinout Raspberry Pi 4B")

_Quelle (GPIO-Pinout): [Hier ...](https://randomnerdtutorials.com/raspberry-pi-pinout-gpios/)_