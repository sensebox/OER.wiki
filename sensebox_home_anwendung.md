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

![bohrung](https://github.com/sensebox/OER/wiki/images_home/bohrung.jpg)


##### 4.1.2 Hauptplatinen festkleben
Dazu setzen wir im Gehäuse einige Klebepunkte mit dem Heißkleber und drücken die Hauptplatine an, bis der Kleber getrocknet ist:

![ankleben](https://github.com/sensebox/OER/wiki/images_home/ankleben.jpg)


##### 4.1.3 Sensoren befestigen
Es sollte darauf geachtet werden, dass ***keine Kleberreste*** auf die Oberseite der Sensorplatinen kommt! Beim festkleben der Sensoren reicht schon ein wenig Heißkleber aus:

![kleber](https://github.com/sensebox/OER/wiki/images_home/kleber.jpg)

Die beiden Lichtsensoren oben auf das sensebox Shield kleben. Die beiden Lichtsensoren sollten "freie Sicht" zum transparenten Deckel haben und nicht von den Kabeln bedeckt werden:

![lichtsensor](https://github.com/sensebox/OER/wiki/images_home/lichtsensor.jpg)

---
Luftdrucksensor ebenfalls im Gehäuse mit etwas Heißkleber weiter vorne befestigen: 

![Sensoren](https://github.com/sensebox/OER/wiki/images_home/sensoren.jpg)


##### 4.1.4 Temperatursensor anbringen 
Im Gehäuse werden Temperatur und Luftfeuchte durch die Eigenwärme des Mikrocontrollers beeinflusst. Daher muss der HDC1008 außerhalb in einem zweiten Gehäuse angebracht werden, in dem er vor Regen oder Spritzwasser geschützt ist. Dazu führen wir das lange Sensor-Verbindungskabel durch die Bohrung nach außen, verbinden es mit dem Sensor welcher in das Gehäuse geklebt wird:

![Thermometer](https://github.com/sensebox/OER/wiki/images_home/tempsen.jpg)


##### 4.1.5 Kabelzugang abdichten
Als letztes noch Strom- und Netzwerkkabel durch das Bohrloch ins Gehäuse legen und anschließen. Damit kein Wasser durch die Kabelführung ins Innere des Gehäuses eindringt, muss diese Öffnung abgedichtet werden. Dazu eignet sich beispielsweise Dichtungsmasse oder auch Heißkleber:

IMAGE

Das Endergebnis:

![Bausatz](https://github.com/sensebox/OER/wiki/images_home/bausatz.jpg)

---

#### 4.2 Aufstellen im Freien
>***ACHTUNG:*** 
Falls der Stromstecker nach draußen verlängert werden muss, ist unbeding darauf zu achten, dass eine wetterfeste Verteilerdose verwendet wird! Diese sollte mindestens die [Schutzart IP65](http://www.ncps.de/NetCare_Trier/Lexikon/IP_Schutzarten/) erfüllen.

Sucht euch einen Standort für die Station, an dem ihr eure Daten aufnehmen wollt. Im besten Falle sollte dieser Standort exponiert unter freiem Himmel sein. Da die Lage der Station allerdings durch länge der Kabel begrenzt ist, werden die privaten Stationen in der Regel auf einem Balkon oder an einer Häuserwand befestigt. 

IMAGE

Zuerst das Netzwerkkabel mit einem Router verbinden, danach den Strom anschließen.

---