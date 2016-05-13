<img src="https://github.com/sensebox/OER/blob/master/senseBox_edu/images/sensebox_logo_neu.png" width="200"/> 


# Die ersten Töne - Nutzung eines Summers 

Bis jetzt ist unsere SenseBox noch recht schweigsam, aber das wollen wir in dieser Station ändern. 

## Ziele der Station
In einem ersten Schritt wollen wir den Summer zum Piepen bringen. In einem zweiten Schritt wollen wir die Lautstärke des Summers verändern und in einem dritten Schritt soll der Summer eine kurze Melodie abspielen. Während die ersten beiden Ziele recht schnell erreicht werden, ist der dritte Teil ein kleines bisschen kniffeliger.   

## Materialien
* Summer
* Potentiometer

## Grundlagen 

Ein Summer oder Piezo ist ein Bauteil, welches elektrische Signale in Töne umwandelt. Die Lautstärke beträgt bis zu 80dB. Der Summer hat zwei Pinne, mit denen er auf das Steckboard gesteckt werden kann. Die Betriebsspannung des Summers liegt zwischen 1V und 12V, wobei er bis zu 19 mA verbraucht. Wie bei der LED kann der Strom nur in eine Richtung fließen. Der  kürzer Pinn muss mit Ground (GND) verbunden werden und der längere mit einer Spannungsquelle.

Das Potentiometer ist ein elektrisches Bauelement dessen Widerstandswert sich stufenlos einstellen lässt. Über einen Widerstandskörper wird der sogenannte Schleifer bewegt. Die Position des Schleifers bestimmten den Widerstand. Gewöhnlich hat Potentiometer drei Anschlüsse. Zwei für den Widerstand und einen dritten für den Abgriff. Unser Potentiometer hat einen maximalen Widerstand von 10k Ohm.

***Achtung!*** *Kleine Potentiometer sind nur für einen relativ geringen Stromfluss konstruiert. Für die elektrischen Bauteile in der SenseBox reicht das Potentiometer aus, doch wenn du Bauteile mit einer größeren Stromaufnahme anschließen möchtest (z.B einen Servomotor) benötigst du ein größeres Potentiometer.*


## Aufbau
### Schritt 1:
Der Summer hat zwei Pinne, mit denen er auf das Steckboard gesteckt werden kann. Wie bei der LED muss der kürzer Pin mit Ground (GND) verbunden werden und der längere mit einer Spannungsquelle in unserem Fall dem 5 Volt Ausgang des Arduinos.  
Wenn ihr den Stromkreis wie in der Grafik steckt und den Arduino mit dem Netzteil verbindet, sollte der Summer  einen lauten Dauerton erzeugen. Damit haben wir unsere erste Aufgabe bereits erledigt. 

<img src="https://github.com/sensebox/OER/blob/master/senseBox_edu/images/station_9_buzzer_simple.png" width="400"/> 

### Schritt 2:
Nun wollen wir ein weiteres Bauteil in unseren Stromkreis integrieren, mit dessen Hilfe sich die Lautstärke des Summers verändern lässt. Wie in älteren Radios wollen wir dazu ein Potentiometer verwenden. 
Verbinde dazu den 5V Ausgang des Arduinos mit dem Potentiometer und dieses mit dem längeren Pin des Summers. Nun musst du den kurzen Pin des Summers noch mit GND verbinden und schon kannst du über das Potentiometer die Lautstärke verändern. 

<img src="https://github.com/sensebox/OER/blob/master/senseBox_edu/images/station_9_buzzer.png" width="400"/> 

**Tipp:** Falls ihr ein paar Informationen zur Funktionsweise eines Potentiometers lesen möchtet, schaut euch den Eintrag im Glossar an. 

**Idee:** Falls du nicht jedes Mal das Kabel ziehen willst um den Summer aus zu schalten, kannst du noch einen Drucktaster einbauen. Wie das geht, siehst du in Station 2. 

### Schritt 3: 
Ein einzelner durchgehender Ton ist nicht besonders spannend unser Summer kann mehr. Wir können dem Summer verschiedene Töne entlocken. Dazu müssen wir spezielle Ausgänge des Arduinos nutzen die dazu in der Lage sind Pulsweiten aus zu geben (Falls du dich für Pulsweiten interessierst kannst du [HIER](http://www.mathias-wilhelm.de/arduino/beginner/pulsweitenmodulation-pwm/ "PWM") mehr erfahren. Für dieses Projekt ist das aber nicht unbedingt nötig). Sie sind dem Zeichen ~ gekennzeichnet. Das sind unter anderem die Pinne 4,5,6,9,10 und 11. Ein Summer setzt jede Pulsweite in einen spezifischen Ton um. 
Wir wollen unser Programm so schreiben, dass eine Note (Tonleiter: c,d,e,f,g,a,h,c) für eine Pulsweite steht.  Dazu benutzen wird das Konstrukt `#define` wie folgt:

```
#define  h     4064    // 246 Hz     
#define  c     3830    // 261 Hz 
#define  d     3400    // 294 Hz
#define  e     3038    // 329 Hz
#define  f     2864    // 349 Hz
#define  g     2550    // 392 Hz
#define  a     2272    // 440 Hz
#define  h     2028    // 493 Hz 
#define  C     1912    // 523 Hz 
#define  E     1518    // 659 Hz
#define  F     1432    // 698 Hz  
#define  R     0       // Define a note, to represent a rest
```
Nun benötigen wir einige Variablen um das spätere Abspielverhalten des Arduinos zu steuern. Die Werte könnt ihr für den Anfang so übernehmen. Wenn ihr später ein fertiges Programm habt, dann könnt ihr verschiedene Werte einsetzen und gucken wie sich das auf die Melodie auswirkt:
``` 
// Set overall tempo
long tempo = 26000;
// Set length of pause between notes
int pause = 1000;
// Loop variable to increase Rest length
int rest_count = 50; 
```
Wir erzeugen uns Variablen, welche wir später benötigen und definieren im SetUp unseren Ausgang  

```
// Initialize core variables
int tone_ = 0;
int beat = 0;
long duration  = 0;
int speakerOut = 9; 

void setup() {
  pinMode(speakerOut, OUTPUT); 
}
```

Jetzt könne wir unsere Melodie in ein Array schreiben und ein weiteres Array, in das wir schreiben, wie lange die entsprechende Note gespielt werden soll:

```
int melody[] = { g, e,R,R,R, e, f, g, E,  E,  C}; //example melodi
int beats[]  = { 8, 8,8,8,8, 8, 8, 8,16, 16, 32};
```
Natürlich dürft ihr hier später eure eigene Melodie einfügen. Dazu könnt ihr im Internet einmal die Noten eures Lieblingssongs suchen. 

Wir schreiben uns eine Hilfsmethode, welche genau einen Ton unsere Melodie abspielt. Dazu überprüft sie in der ersten If-Anweisung ob es sich um eine Note oder eine Pause handelt. Falls es sich um eine Note handelt, wird die Note in einer Schleife für `duration` Millisekunden gespielt.  :
```
void playTone() {
  long elapsed_time = 0; 
  if (tone_ > 0) { // if this isn't a Rest beat
    while (elapsed_time < duration) { 

      digitalWrite(speakerOut,HIGH);
      delayMicroseconds(tone_ / 2);

      // DOWN
      digitalWrite(speakerOut, LOW);
      delayMicroseconds(tone_ / 2);

      // Keep track of how long we pulsed
      elapsed_time += (tone_);
    }
  }
  else { // Rest beat; 
    for (int j = 0; j < rest_count; j++) { 
      delayMicroseconds(duration/2);  
    }                                
  }                                
}
```
Nach dem wir jetzt einen Ton abspielen können, soll eine weitere Hilfsmethode die gesamte Melodie abspielen. Dazu geht eine Vorschleife unser Array melodi[] durch und ruft für jeden Eintrag die Hilfsfunktion `palyTone()` auf, die wir weiter oben programmiert haben. Zusätzlich wird nach jeder Note eine kurzer delay eingefügt. 
```
int MAX_COUNT = sizeof(melody) / 2; // number of tones

void playMelody(){
 
  for (int i=0; i<MAX_COUNT; i++) {
    tone_ = melody[i];
    beat = beats[i];

    duration = beat * tempo; // Set up timing

    playTone();
    
    delayMicroseconds(pause);
  }
}

```
Es fehlt uns nur noch die Hauptschleife, welche den Ablauf des Programms steuert. 
```
void loop() {  
  playMelody();   
}
 ```

**Idee:** Falls ihr für eure Melodie höhere oder tiefere Töne benötigt, so könnt ihr euch diese wie im Beispiel definieren. Wie viel Hertz ein Ton hat könnt ihr [HIER](http://www.phy.mtu.edu/~suits/notefreqs.html) nachschauen. Diesen Wert müsst ihr dann mit einem anti proportionalen Dreisatz umrechnen. Aber Achtung! Zwei Variablen im Programm dürfen nicht den gleichen Namen haben!
