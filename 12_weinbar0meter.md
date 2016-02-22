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
Baue die Schaltung wie folgt auf:

<img src="https://github.com/sensebox/OER/blob/master/senseBox_edu/images/barOmeter_bb.png"/> 

##Vorlage
Der folgende Code reicht zum Auslesen des Lichtsensors (photocell). 

```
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

Das Auslesen des Sensors sollte in der void loop() Funktion stattfinden. 

Um Dir Informationen aus deinem Programm (z.B. den Wert einer Variable) anzeigen zu lassen, verwendest du den Seriellen Monitor (Button rechts oben in der Arduino IDE).
Um Ausgaben im Seriellen Monitor zu ermöglichen, musst du folgenden Befehl zur setup Funktion hinzufügen:
```
Serial.begin (9600)
```
Die Zahl 9600 steht dabei die Schrittgeschwindigkeit (auch Baudrate genannt).
Zur Ausgabe der Informationen benutzt du in der loop-Funktion die Befehle

```
Serial.print(Variable);
Serial.println(Variable);	
```

##Aufgabe 1
Baue eine Ausgabe des Messwertes in Dein Programm ein, damit Du den Schwellenwert für die Helligkeit besser anpassen kannst. 

***Tipp:*** *Verwende dazu die if-else-Bedingung*

##Aufgabe 2

Erweitere die Schaltung um ein Mikrofon. Das Mic Breakout ist auch ein analoger Sensor, der genau so angeschlossen wird wie die Photozelle. Passe die If-Else Bedingung um die Abfrage eines ausgelesenen Wertes aus dem Mikrofon an.
