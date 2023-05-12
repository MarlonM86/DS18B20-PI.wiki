### Hier die Installationsanleitung:

__Für die nächsten Schritte, brauchen wir die Kommandozeile. Öffnen Sie bitte das Terminal, wenn Sie eine graphische Oberfläche haben.__

1. Erstellen des Installations-Scriptes auf dem OS
   1. Bitte öffne Sie eine leere Datei mit `sudo nano install-ds18b20.sh`
   2. Kopieren Sie den Inhalt der Installationsdatei ["DS18B20.sh"](https://raw.githubusercontent.com/MarlonM86/DS18B20-PI/main/DS18B20.sh) in die leere Datei auf dem Raspberry Pi.
   3. Speichern Sie die Datei mit `Str + O` und schließen Sie diese anschließend mit `Strg + X`.

2. Ausführen des Installations-Scriptes
   1. Um die Datei ausführen zu können, müssen erst ein paar Berechtigungssachen geregelt werden: `sudo chmod +x install-ds18b20.sh`
   2. Zum anstoßen der Installation, führen Sie bitte das Script mit folgendem Befehl aus: `./install-ds18b20.sh`
   3. Jetzt wird das Script durchlaufen und verschiedene Pakete installieren und Datei von diesem Projekt herunterladen.
