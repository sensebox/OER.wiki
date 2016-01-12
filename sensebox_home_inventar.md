> **Warnhinweise:**

> - Durch elektrostatische Entladung können die Bauteile beschädigt oder sogar zerstört werden! Daher solltet ihr euch z.B. an einem Heizungsrohr entladen, bevor ihr mit dem Aufbau anfangt.
> - Elektronische Bauteile und Leiterplatten können Chemikalien enthalten. Daher solltet ihr nach dem Aufbau oder Gebrauch euch die Hände waschen.
> - Elektronik sollte umweltfreundlich entsorgt werden und bei Sammelstellen abgegeben werden.

---


#### 1.1 Inventarliste
Bevor es los geht solltet ihr überprüfen ob alle Bauteile vorhanden sind.

##### 1.1.1 Inhalt der SenseBox

**Basisstation bestehend aus drei Platinen:**

- Zu unterst der Mikrocontroller Wattuino Uno, der die angeschlossenen Sensoren ausließt und die Messungen ins Internet überträgt
- Das W5500 Ethernet Shield in der Mitte ist eine Netzwerkkarte und wird für die Internetverbindung benötigt
- Ganz oben in grün ist unser SenseBox Shield, an dem die Sensoren angeschlossen werden

**Grundausstattung mit vier Sensoren:**
 
- Kombiniertes Thermo- und Hygrometer HDC1008 – Temperatur in Grad Celsius (°C) und relative Luftfeuchte in Prozent (%)
- Barometer BMP280 – Luftdruck in Pascal (pa)
- Luxmeter TSL45315 – Beleuchtungsstärke des sichtbaren Lichts in Lux (lx)
- UV-Lichtsensor VEML6070 – Intensität der ultravioletten Strahlung in Mikrowatt pro Quadratzentimeter (μW/cm2)

**Anschlusskabel für Sensoren und USB-Verbindung**
 
- 1x USB-Kabel für den Anschluss des Mikrocontrollers an den Computer
- 1x langes Verbindungskabel für kombiniertes Thermo- bzw. Hygrometer
- 3x kurzes Verbindungskabel für Barometer, Luxmeter und UV-Lichtsensor

**Netzteil**

- 9V Netzteil (670mA)

##### 1.1.2 NICHT im Lieferumgfang enthalten

- LAN-Kabel für den Anschluss der senseBox an euren Router
- Gehäuse für eine wetterfeste Unterbringung der Elektronik
- Werkzeuge für den Aufbau wie z.B. Heißklebepistole

---

### 1.2 Aufbau der SenseBox
Hier wird in nur wenigen Schritten eure Messstation zusammengebaut. 

> Die senseBox wird entweder über das USB-Kabel oder über das Netzteil mit Strom versorgt. Das Netzteil braucht ihr erst später, um die Station draußen aufzubauen.

Im Bausatz der senseBox:home befinden sich vier kleinen Platinen mit den Sensoren. Die eigentlichen Sensoren sind nur wenige Millimeter groß und befinden sich auf der Oberseite der Platinen. Um einer Beschädigung vorzubeugen, solltet ihr die kleinen Sensoren nicht berühren, sondern die Platinen nur am Rand anfassen. Der Anschluss der Sensoren ist denkbar einfach: Benutzt die Verbindungskabel, um die Sensoren mit den mittleren Steckplätzen auf der Basisstation zu verbinden. Welchen Anschluss ihr dabei nutzt spielt keine Rolle.
![Connection](https://github.com/sensebox/OER/wiki/images_home/02_connection.png)

> Das lange Verbindungskabel ist für den HDC1008 gedacht!


---

#### Weiter zu Kapitel 2 geht es [hier] (https://github.com/sensebox/oer/wiki/sensebox_home_aufbau).