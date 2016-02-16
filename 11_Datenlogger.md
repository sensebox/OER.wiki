<img src="https://github.com/sensebox/OER/wiki/images_edu/sensebox_logo_neu.png" width="200"/> 

#SD-Datenlogger mit Zeitstempel

In der folgenden Kurzen Anleitung wird beschrieben, wie du Messwerte verschiedener Sensoren auslesen kannst und diese anschließend mit einem Zeitstempel versehen auf SD-Karte speichern kannst.

##Materialien
+ Arduino Uno
+ senseBox-Shield
+ microSD-Karte
+ Sensor (nach Wunsch)

##Grundlagen
Um Daten auf SD-Karte zu speichern stellt das senseBox-Shield einen microSD-Karten Slot bereit. Eine direkt verbaute RTC (Real-Time-Clock) hilft dabei Daten mit einem Zeitstempel zu versehen. Die Sensordaten werden ausgelesen und anschließend als .csv (comma-seperated-value) Datei gespeichert.

##Vorlage
Die Folgende Code Vorlage beinhaltet alle Bestandteile um Daten auf SD-Karte zu speichern. Nun muss nur das Auslesen des Sensors in die Code-Vorlage integriert werden und schon können die Messwerte gespeichert und ausgelesen werden. 

```
/*
  senseBox Datenlogger


*/

#include <SPI.h> //wichtige Libraries für das Speichern von Daten auf SD-Karte
#include <SD.h>


const int chipSelect = 4; //

void setup() {
  Serial.begin(9600);
  while (!Serial) {
    ;
  }


  Serial.print("Initialisiere SD-Karte");

  // Überprüfe ob eine SD-Karte eingelegt ist.
  if (!SD.begin(chipSelect)) {
    Serial.println("Karte nicht gefunden");
    return;
  }
  Serial.println("Karte erfolgreich initialisiert");

}

void loop() {

  //Auslesen der Sensoren und schreiben der Daten auf SD-Karte
  File dataFile = SD.open("datalog.txt", FILE_WRITE);
  
    float Messwert = // auslesen des Sensors
    dataFile.print(Messwert);
    dataFile.println(";");

  
  // Wenn die Datei geöffnet ist
  if (dataFile) {
    dataFile.close();
  }
  // Falls die Datei nicht geöffnet werden kann, soll eine Fehlermeldung ausgegeben werden
  else {
    Serial.println("Fehler beim Öffnen!");
  }
  delay(1000);
}
```

Das Auslesen des Sensors sollte in der void loop () nach dem öffnen der Datei stattfinden. 
