
###2. Treiber und Softwareinstallation
>Bei den neusten Versionen unserer Bausätze, die das Genuino Uno Board enthalten ist eine Teiberinstallation (Sektion 2.3) nicht mehr notwendig. Besitzer der Bausätze mit Wattuino Uno Board müssen diesen Schritt jedoch ausführen!

Bevor die senseBox aktiviert werden kann, müsst ihr Treiber sowie eine Software auf eurem Computer installieren. Außerdem ist es vor Inbetriebnahme der SenseBox ratsam einen Testlauf durchzuführen, um zu überprüfen ob die Sensoren korrekt funktionieren und die Kommunikation mit dem Internet reibungslos läuft.

Wie oben bereits angedeutet, gibt es die senseBox:home mit verschiedenen Microkontroller Boards. Unterhalb im linken Bild ist der Kontroller der neuen Version abgebilden, der Genuino Uno und im rechten Bild das Board der alten Version, der Wattuino Uno.

| ![Wattuino Uno](https://github.com/sensebox/OER/wiki/images_home/wattuino.jpg) | ![Genuino Uno](https://github.com/sensebox/OER/wiki/images_home/genuino.jpg) |

Falls etwas bei dem Testlauf schief geht, meldet euch am besten bei unserem Support unter sensebox.support@uni-muenster.de.

####2.1 Arduino Software herunterladen
>Für einen reibungslosen Ablauf bitte Arduino 1.6.5 oder höher nutzen.

Das Mainboard der SenseBox ist eine modifizierte Version des Arduino Uno Mikrocontrollers. Um ein Programm auf das Board zu laden, braucht ihr die integrierte Entwicklungsumgebung von Arduino, kurz Arduino IDE. So ladet ihr die neuste Version als Zip-Dateien von der Arduino Homepage herunter:

####[www.arduino.cc/en/main/software](https://www.arduino.cc/en/main/software)

![Arduino_DL](https://github.com/sensebox/OER/wiki/images_home/03_arduino-dl.png)

Arduino ist ein Open-Source Projekt und wird durch Spenden mit finanziert. Daher werdet ihr vor dem Download nach einer Spende gefragt, das könnt ihr überspringen indem ihr auf „Just Download“ klickt.

![Arduino_donate](https://github.com/sensebox/OER/wiki/images_home/04_donate.png)

Legt auf eurer Festplatte einen neuen Ordner an und entpackt darin die Zip-Datei.

####2.2 Arduino Erweiterungen installieren
Um die Sensoren und die Netzwerkkarte nutzen zu können, müssen noch ein paar Erweiterungen installiert werden. Ladet auf der folgenden Seite die Erweiterungen herunter:

####[SenseBox Downloads](https://github.com/sensebox/oer/wiki/Downloads)

Integriert nun die beiden Ordner „examples“ und „libraries“ aus dem Verzeichnis in den Arduino Ordner. Wenn ihr gefragt werdet ob bestehende Dateien ersetzt werden sollen, folgt den Anweisungen unten auf der Seite.

![Copy](https://github.com/sensebox/OER/wiki/images_home/06_copy.png)

Setzt nun, wie unten dargestellt, im ersten Dialogfeld den Haken unten und bestätigt mit „Ja“. Daraufhin öffnet sich ein neues Fenster, in dem ihr wieder den Haken setzt, und „Kopieren und ersetzen“ auswählt.

![Replace](https://github.com/sensebox/OER/wiki/images_home/07_replace.png)

####2.3 Treiber Installieren
>Bitte Treiberversion 2.12.06 oder höher installieren!


Ladet zum Schluss noch einen aktuellen FTDI Treiber für euer Betriebssystem runter und installiert ihn. Den passenden Treiber findet ihr in einer Tabelle weiter unten auf der Seite:

####[www.ftdichip.com/Drivers/VCP.htm](http://www.ftdichip.com/Drivers/VCP.htm)

![FTDI_Driver](https://github.com/sensebox/OER/wiki/images_home/08_driver.png)

Entpackt die Datei und installiert den Treiber mit einem Doppelklick auf „dpinst-x86.exe“. Falls ihr ein 64 Bit Betriebssystem nutzt, erscheint eine Meldung, woraufhin ihr die Anwendung „dpinst-amd64.exe“ ausführen müsst. Nachdem die Installation fertig ausgeführt wurde sollte folgender Dialog erscheinen:

![Ready](https://github.com/sensebox/OER/wiki/images_home/09_ready.png)

Verbindet die senseBox über das USB-Kabel mit eurem Computer. Wenn ihr die senseBox zum ersten Mal mit dem Computer verbindet müsst ihr kurz warten, bis der Mikrocontroller von Windows erkannt wurde. Das kann unter Umständen ein paar Minuten dauern. Unten rechts in der Taskleiste wird dann eine entsprechende Meldung erscheinen:

![Tray](https://github.com/sensebox/OER/wiki/images_home/10_tray.png)

####2.4 Sensoren testen
Weiter geht’s mit den folgenden Schritten:

 - Arduino Anwendung starten
 - Unter Werkzeuge → Board das Arduino Uno auswählen
 - Unter Werkzeuge → COM-Port den entsprechenden Anschluss wählen

Falls bei Schritt 3 mehrere Auswahlmöglichkeiten angezeigt werden, müsst ihr zuerst den richtigen COM-Port im Geräte Manager raus suchen. Dazu findet ihr eine ausführliche Beschreibung im Anhang. Ladet nun das Programm, um die Sensoren zu testen und übertragt es auf die Messstation:

 - In der Menüleiste Datei → Beispiele → SenseBox → _01_sensor_test auswählen
 - Das Programm über das **Pfeil** Icon auf den Mikrocontroller laden
 - Warten bis das Programm übertragen wurde
 - Den seriellen Monitor über das **Lupe** Icon starten

Ihr könnt durch experimentieren überprüfen, ob Temperatur, Luftfeuchtigkeit oder
Beleuchtungsstärke sich verändern. Der Luftdruck lässt sich nicht ohne weiteres beeinflussen. Er sollte grob, je nach Höhenlage und Wetterverhältnissen, zwischen 600 hPa und 1000 hPa liegen. Die Intensität des UV-Lichts kann nur mit speziellen Lampen oder durch direkte Sonneneinstrahlung getestet werden. In einem geschlossen Raum sollte keine bzw. nur minimale UV-Strahlung gemessen werden können.

![Serial](https://github.com/sensebox/OER/wiki/images_home/11_serial1.png)

####2.5 Verbindung zur openSenseMap testen
Nun wird noch die Internetverbindung getestet:

- Seriellen Monitor (Fenster mit den Messwerten) schließen
- Netzwerkkabel von eurem Heimnetzwerk mit der senseBox verbinden
- In Menüleiste Datei → Beispiele → senseBox → _02_network_test auswählen
- Das Programm über das **Pfeil** Icon auf den Mikrocontroller laden
- Den seriellen Monitor über das **Lupe** Icon starten

Wenn die Verbindung klappt, bekommt ihr eine entsprechende Meldung im seriellen Monitor angezeigt.

![Serial2](https://github.com/sensebox/OER/wiki/images_home/12_serial2.png)

> Damit die Datenübertragung funktioniert darf der Prot 8000 nicht von eurem Router geblockt werden. Im Normalfall ist dieser Port aber frei gegeben.

---

#### Weiter zur Onlineregistrierung in Kapitel 3 geht es [hier](https://github.com/sensebox/oer/wiki/sensebox_home_reg).