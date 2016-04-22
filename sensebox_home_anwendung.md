>***Hinweis:***
Ein Gehäuse speziell für die senseBox:home befindet sich noch in der Entwicklung. Der hier gezeigte Aufbau ist daher nur ein Beispiel dafür, wie sich die Komponenten anbringen lassen. Beim Aufbau ist auch immer etwas Kreativität gefragt um die Station individuell an den Aufstellungsort anzupassen!

### 4. Beispielanwendung
Die Beispielanwendung setzt voraus, dass die senseBox vorher auf der openSenseMap registriert und programmiert wurde ([siehe Schritt 3](https://github.com/sensebox/oer/wiki/sensebox_home_reg)).

Um die senseBox draußen aufzubauen, braucht ihr noch ein ausreichend langes Netzwerkkabel, sowie ein wasserfestes Gehäuse. Bei dem Gehäuse müsst ihr darauf achten, dass es einen transparenten Deckel ohne Lichtfilterwirkung hat, damit sinnvolle Lichtmessungen gemacht werden können. Zusätzliche Kosten für ein Gehäuse belaufen sich auf ca. 20€.

Zudem braucht ihr noch eine Heißklebepistole, Bohrmaschine ,Schraubendreher sowie ein paar Kabelbinder zur Befestigung.

---

#### 4.1 Gehäuseaufbau
Für unseren Testaufbau benutzen wir [dieses Gehäuse](http://www.farnell.com/datasheets/1706903.pdf) der Firma FIBOX:

![FIBOX](https://github.com/sensebox/OER/wiki/images_home/Fibox.jpg)

[Hier zu bestellen](http://de.farnell.com/fibox/pc-d-85-t/box-polycarbonat-ip67-deckel-klar/dp/1004124) beim Farnell Onlineshop.


##### 4.1.1 Kabelführung bohren
Durch eine ca. 15mm breite Bohrung im Boden des Gehäuses werden Strom- und Netzwerkkabel gelegt, sowie das lange Verbindungskabel für den HDC1008 Temperatur-/Luftfeuchtesensor:

| | |
|---|---|
|![bohrung 1](https://github.com/sensebox/OER/wiki/images_home/bohrung_1.jpg) | ![bohrung 2](https://github.com/sensebox/OER/wiki/images_home/bohrung_2.jpg)|


##### 4.1.2 Hauptplatinen festkleben
Dazu setzen wir im Gehäuse einige Klebepunkte mit dem Heißkleber und drücken die Hauptplatine an, bis der Kleber getrocknet ist:

![ankleben](https://github.com/sensebox/OER/wiki/images_home/angeklebt.jpg)


##### 4.1.3 Sensoren befestigen
Es sollte darauf geachtet werden, dass ***keine Kleberreste*** auf die Oberseite der Sensorplatinen kommt! Beim festkleben der Sensoren reicht schon ein wenig Heißkleber aus.



Die beiden Lichtsensoren oben auf das sensebox Shield kleben. Die beiden Lichtsensoren sollten "freie Sicht" zum transparenten Deckel haben und nicht von den Kabeln bedeckt werden.

| | |
|---|---|
| ![Sensor ankleben 1](https://github.com/sensebox/OER/wiki/images_home/sensor_ankleben_1.jpg) | ![Sensor ankleben 2](https://github.com/sensebox/OER/wiki/images_home/sensor_ankleben_2.jpg) |

---
Luftdrucksensor ebenfalls im Gehäuse mit etwas Heißkleber weiter vorne befestigen:

| | |
|---|---|
| ![Luftdruck ankleben 1](https://github.com/sensebox/OER/wiki/images_home/luftdruck_ankleben_1.jpg) | ![Luftdruck ankleben 2](https://github.com/sensebox/OER/wiki/images_home/luftdruck_ankleben_2.jpg) |


##### 4.1.4 Temperatursensor anbringen
Im Gehäuse werden Temperatur und Luftfeuchte durch die Eigenwärme des Mikrocontrollers beeinflusst. Daher muss der HDC1008 außerhalb in einem zweiten Gehäuse angebracht werden, in dem er vor Regen oder Spritzwasser geschützt ist. Dazu führen wir das lange Sensor-Verbindungskabel durch die Bohrung nach außen und verbinden es mit dem Sensor.

![Thermometer](https://github.com/sensebox/OER/wiki/images_home/temp_aussen.jpg)


##### 4.1.5 Strom- und Netzwerkanschluss
Um die senseBox mit Strom zu versorgen, kann ein Power over Ethernet Adapter verwendet werden. Dieser wird an den Netzwerk- und Stromanschluss der Hauptplatinen angeschlossen. Danach kann das Ethernetkabel durch das Bohrloch geführt und in den Adapter gesteckt werden.

| | |
|---|---|
| ![Power over Ethernet 1](https://github.com/sensebox/OER/wiki/images_home/POE_1.jpg) | ![Power over Ethernet 2](https://github.com/sensebox/OER/wiki/images_home/POE_2.jpg) |

Nun kann das Gehäuse verschlossen werden.

##### 4.1.6 Temperatursensorgehäuse
Damit der Temperatur- und Luftfeuchtesensor durch Regen und Schmutz geschützt ist, wird er in einem eigenen Gehäuse untergebracht. Dazu den Sensor einfach in das Gehäuse schieben und danach die Klappe aufschieben.

![Temperatursensorgehäuse](https://github.com/sensebox/OER/wiki/images_home/temp_gehaeuse.jpg)

Das Gehäuse kann danach etwa mit Heißkleber an das ursprüngliche Gehäuse geklebt werden.

##### 4.1.7 Kabelzugang abdichten
Damit kein Wasser durch die Kabelführung ins Innere des Gehäuses eindringt, muss diese Öffnung abgedichtet werden. Dazu eignet sich beispielsweise Dichtungsmasse oder auch Heißkleber:

![Abdichten](https://github.com/sensebox/OER/wiki/images_home/abdichten.jpg)

##### Das Endergebnis:
Zuletzt noch den zweiten Power over Ethernet Adapter mit dem Ende des Ethernetkabels verbinden.

![Bausatz](https://github.com/sensebox/OER/wiki/images_home/endergebnis.jpg)

---

#### 4.2 Aufstellen im Freien
>***ACHTUNG:***
Falls der Stromstecker nach draußen verlängert werden muss, ist unbeding darauf zu achten, dass eine wetterfeste Verteilerdose verwendet wird! Diese sollte mindestens die [Schutzart IP65](http://www.ncps.de/NetCare_Trier/Lexikon/IP_Schutzarten/) erfüllen.

Sucht euch einen Standort für die Station, an dem ihr eure Daten aufnehmen wollt. Im besten Falle sollte dieser Standort exponiert unter freiem Himmel sein. Da die Lage der Station allerdings durch länge der Kabel begrenzt ist, werden die privaten Stationen in der Regel auf einem Balkon oder an einer Häuserwand befestigt.

![Bausatz](https://github.com/sensebox/OER/wiki/images_home/mario_sensebox.jpeg)

Zuerst das Netzwerkkabel mit einem Router verbinden, danach den Strom anschließen.

---
