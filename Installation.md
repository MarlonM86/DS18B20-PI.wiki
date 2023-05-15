### Hier die Installationsanleitung:

__Für die nächsten Schritte, brauchen wir die Kommandozeile. Öffne bitte das Terminal, falls du eine graphische Oberfläche haben solltest, wenn nicht, schalte dich per SSH auf den PI.__

0. Vorbereitung:
   - Bitte aktiviere vor dem installieren, die 1-Wire-Schnittstelle, des Raspberry Pis, das findet man, im Startmenü, unter:
     - Einstellungen --> Raspberry Pi-Konfiguration
     - gehe dann zum Reiter Schnittstellen und aktiviere den Eindraht-Bus, oder auch 1-Wire:
       ![Raspberry-Konfiguration](https://www.sivakids.de/wp-content/uploads/2021/06/raspberry-pi-temperatursensor-aktivierung-schnittstelle-eindraht-bus.jpg "1-Wire-Aktivierung")

       _Quelle (Bild Raspberry Konfiguration): [Hier ...](https://www.sivakids.de/raspberry-pi-temperatursensor/)_ 
     - Die Frage nach einem Neustart, beantworten wir mit "ja".

1. Erstellen des Installations-Scriptes auf dem OS
   1. Bitte öffne eine leere Datei mit `sudo nano install-ds18b20.sh`
   2. Kopiere den Inhalt der Installationsdatei ["DS18B20.sh"](https://raw.githubusercontent.com/MarlonM86/DS18B20-PI/main/DS18B20.sh) in die leere Datei auf dem Raspberry Pi.
   3. Speichere die Datei mit `Str + O` und schließe diese anschließend mit `Strg + X`.

2. Ausführen des Installations-Scriptes
   1. Um die Datei ausführen zu können, müssen erst ein paar Berechtigungssachen geregelt werden: `sudo chmod +x install-ds18b20.sh`
   2. Zum anstoßen der Installation, führ bitte das Script mit folgendem Befehl aus: `./install-ds18b20.sh`
   3. Jetzt wird das Script durchlaufen und verschiedene Pakete installieren und Datei von diesem Projekt herunterladen.
