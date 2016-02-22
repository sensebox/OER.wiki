<img src="https://github.com/sensebox/OER/wiki/images_edu/sensebox_logo_neu.png" width="200"/> 

#Weinbar0meter

In der folgenden kurzen Anleitung wird beschrieben, wie du die Stimmung in der Weinbar messen und eine Auskunft darüber geben kannst.

##Materialien
+ Arduino Uno
+ Photozelle (Analoger Sensor)
+ Mikrofon (Mic Breakout)
+ grüne LED
+ rote LED 

##Grundlagen
Wir messen die Stimmung im Weinkeller mit den Parametern Helligkeit und Lautstärke. Ist es eher dunkel und eher Laut ist die Stimmung gut. Ansonsten nicht... 

##Aufbau
<img src="https://github.com/sensebox/OER/blob/master/senseBox_edu/images/barOmeter_bb.png"/> 
![Aufbau_weinbar0meter](https://github.com/sensebox/OER/wiki/images_edu/bar0meter_bb.png)

##Vorlage
Die Folgende Code Vorlage beinhaltet alle Bestandteile um Daten auf SD-Karte zu speichern. Nun muss nur das Auslesen des Sensors in die Code-Vorlage integriert werden und schon können die Messwerte gespeichert und ausgelesen werden. 

```
/*
  senseBox Datenlogger Vorlage
Das Auslesen der jeweiligen Sensoren muss in der void loop() stattfinden und individuell angepasst werden

*/

/*
 * WeinbarOmeter
 */


int photocell   = A2;    // select the input pin for the photocell
int redLedPin   = 12;      // select the pin for the LED
int greenLedPin = 13;
int lightValue  = 0;  // variable to store the value coming from the sensor

void setup() {
  pinMode(redLedPin, OUTPUT);
  pinMode(greenLedPin, OUTPUT);

}

void loop() {
  //read light value
  lightValue = analogRead(photocell);
  Serial.println(lightValue);

  
  if(lightValue > 650 )
  {
   
     //turn red on
      digitalWrite(redLedPin, HIGH);
      //turn green off
      digitalWrite(greenLedPin, LOW);
 
  }
  else
  {
    //turn green on
    digitalWrite(greenLedPin, HIGH);
    //turn red off
    digitalWrite(redLedPin, LOW);
  }
  delay(200);
}
```

Das Auslesen des Sensors sollte in der void loop () nach dem öffnen der Datei stattfinden. Die Informationen zum Auslesen der Sensoren finden sich in den Datenblättern und Beispielcodes der Hersteller und müssen individuell angepasst werden. Die jeweiligen Messwerte werden mit dem Befehl ```dataFile.print(Messwert); ``` in eine Zeile der CSV-Datei geschrieben. Der Zusatz ```ln``` erzeugt einen Zeilenumbruch. Über den Befehl ```delay(Mikrosekunden)``` kann das Mess- und Speicherintervall angepasst werden.

