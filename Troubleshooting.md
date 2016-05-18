# Troubleshooting

> Das Troubleshooting befindet sich noch im Aufbau. Solltet ihr einen Fehler feststellen, meldet euch bitte bei uns oder erstellt über Github ein Issue im jeweiligen Repository.

### Infos zu Sensoren und Komponenten
Hier gibt es weitere Informationen zu den Sensoren und Bauteilen, die in der senseBox verwendet werden:

| Bauteil | Produzent | Datenblatt |
|-------|-----------------|------------|
|HDC1008 Breakout | [Watterott](https://github.com/watterott/HDC100X-Breakout)  | [Texas Instruments](http://www.ti.com/lit/ds/symlink/hdc1008.pdf)  |
|BMP280 Breakout| tbd | tbd |
|TSL45315 Breakout| tbd | tbd |
|VEML6070 Breakout | [Watterott](https://github.com/watterott/VEML6070-Breakout) | [Vishay](http://www.vishay.com/docs/84277/veml6070.pdf) |
|Wattuino Uno| tbd | tbd |
|Wiznet W5500 Ethernet Shield| tbd | tbd |
|SenseBox Shield| tbd | tbd |

---

## I²C Sensoren werden nicht erkannt

Wenn ein Sensor keine oder offensichtlich inkorrekte Werte zurückgibt, können zwei Probleme zugrundeliegen:

1. Die Verkabelung stimmt nicht. Prüfe ob `SDA` mit `A4`, `SCL` mit `A5` auf dem Arduino verbunden sind, und die richtige Spannung anliegt.
2. Die eventuell verwendete Bibliothek sucht den Sensor unter der falschen I²C-Addresse. Um zu prüfen unter welcher Addresse ein Sensor zu finden ist, kann ein Scanner eingesetzt werden der alle verfügbaren I2C Kanäle nach angeschlossenen Geräten absucht.
Erstellt hierzu einen neuen Arduino Sketch und verwendet den [hier](http://playground.arduino.cc/Main/I2cScanner) verfügbaren Quellcode. Wenn der Sketch auf das Arduino hochgeladen wurde, werden im Seriellen Monitor (`ctrl + shift + m`) belegte Addressen am I2C Anschluss angezeigt.

Hier eine Übersicht der üblichen I²C Sensor-Adressen:

| Sensor | I²C Addresse(n) |
|--------|--------------------|
|BMP280  | `0x77`|
|VEML6070| `0x38`, `0x39` |
| RV8523 (RTC) | `0x68` |