# Codestyle

## Naming Convention
#### General
* Stil: `camelCase`
* Ausnahme: Konstanten mit "screaming" `SNAKE_CASE`
* alle Benennungen auf Englisch
* Alle Namen sollten sprechend sein, sodass der Leser weiß, worum es geht
* Namen dürfen dafür auch mal länger sein --> Faustregel: je öfter das Objekt benutzt wird, desto kürzer der Name
* Zahlen in Namen ausschreiben `devOne` `devTwo` ...

#### Packages
* alles klein
* sind i.d.R. Nomen
* Beispiel: `package konto` `package lager`

#### Class
* sind Nomen (ebenso davon erstellte Objekte)
* 'CamelCase` (also vorne groß)
* Beispiel: `WorkerModel` `TimeController`

#### Interface
* sind Nomen 
* `CamelCase` (also vorne groß)
* Ergänzung von "I" am Anfang für Interface
* Beispiel: `IWorkerModel` `ITimeController`

#### Methods
* sind Verben/Tätigkeitsbeschreibungen
* `camelCase` (also vorne klein)
* Beispiel: `getWorkerId` `setTimeToZero` `doSomethinge`

#### Variables
* enthalten Eigenschaften, sollten also Nomen sein
* 'camelCase' (also vorne klein)
* kurz und aussagekräftig
* Beispiel: Variable `color` wird vom Objekt `car` über `car.color` aufgerufen --> `color` bezieht sich also auf das Objekt `car`--> wir brauchen Variable dadurch nicht `carColor` nennen (Variablen sind Teil des Klassenmodells & stehen im direkten Kontext zum Modell, daher können Redundanzen vermieden werden)

#### Throwaway Variables
* existieren nur temporär
* einzelner Buchstabe ausreichend 
* Beispiel: `for(int i = 0; i < xx; i++){}`

#### Constance
* `SNAKE_CASE` (screaming Snake_Case, nur Großbuchstaben)
* Worttrennung mit Underscore "_"
* Beispiel: `static final int MIN_MOOD = 7;` `static final GET_MY_MOOD_LEVEL = 10;`


## Lines
#### Line Length
* nicht länger als 80 Zeichen
#### Einzug
* gewöhnlich: 4
* für bessere Lesbarkeit ggf.: 8
#### Wrapping Lines
wenn Expression nicht in eine Zeile passt , dann füge Zeilenumbruch ein
* nach einem Komma
* vor einem Operator
* Bevorzugt: higher-level Breaks to lower-level Breaks, d.h. löse keine zusammengehörigen und höhenwertigen Operationen auf
* Beispiel:  `longName1 = longName2 * (longName3 + longName4 - longName5) + 4 * longname6;` --> nach der Klammer umbrechen, nicht innerhalb
* Ausrichtung der Umbruchzeile auf Höhe des Anfang der Expression der vorherigen Zeile

## Declaration & Initialization
#### Declaration
* 1 Deklaration / Zeile
* Deklaration am Anfang von Blöcken, nicht erst da, wo sie gebraucht werden
#### Initalization
* Initialisiere (wenn möglich) da, wo Variable deklariert wird