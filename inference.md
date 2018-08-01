![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Inferenzen (inference)

Die Service-Klasse *inference* ermöglicht einen unmittelbaren Zugriff auf statistische und semantische Heuristiken, die dabei unterstützen können, komplexere Workflows zu generieren oder kleinere Teilaufgaben zu erfüllen. So lässt sich bestimmen, wie verwandt zwei Elemente zueinander sind, wie häufig sie im statistischen Mittel miteinander auftreten oder ob sie sich gegenseitig ausschließen.

## Use-Cases


>  Zuordnung einer Ursache oder Diagnose zu einem bereits erfassten Assessment.<br/>
>  Ordnen einer Menge pflegerischer Elemente nach Themen oder Ähnlichkeit.<br/>
>  Suche nach bisher unentdeckten Korrelationen zwischen pflegerischen Aspekten.<br/>
>  Überprüfung, ob zwei Elemente gemeinsam auftreten können oder sich ausschließen (z.B. HochaltrigAlter_ und Stillen_).


## Service /P

### Service-URL

```
http://[server]:[port]/NksService/rest/v2/inference/p
```

### Service-Spezifikationen

|Modus|Logik|Beschreibung|
|:----|:----|:-----------|
|0    | CONCURRENT P | Gleichzeitige Wahrscheinlichkeit P(A, B) |
|1    | CONDITIONAL P | Bedingte Wahrscheinlichkeit P(A | B) |
|2    | INTERCEPTION |	Semantische Überschneidung INC(A, B) |

Aus zwei Mengen aus Elementen (in der Abbildung eine Menge von Buchstaben und eine von Zahlen) wird das karthesische Produkt (auch Kreuzprodukt genannt) gebildet. Zwischen diesen sich ergebenen Paaren (z.B. a und 3) werden je nach Modus gleichzeitige, bedingte (Element aus der Menge 1 unter der Bedingung des Elementes aus Menge 2) Wahrscheinlichkeiten oder die semantische Überschneidung berechnet. Ergebnis ist eine Liste mit Paaren und deren gemeinsamene Werte (z.B. a, 4, 0.015). Die Werte für die Wahrscheinlichkeiten liegen zwischen stets zwischen 0 und 1.

![karthesian](https://user-images.githubusercontent.com/31239752/43445700-52e9426a-94a7-11e8-837c-93fb03b13320.PNG)

### Beispiel eine Anfrage als Json-Objekt:

```
{
  "codes1": [
    "a",
    "b",
    "c",
    "d"
  ],
  "codes2": [
    "1",
    "2",
    "3",
    "4"
  ]
}
```


## Service /C

Der Service C steht für 'Contradiction', wertet also für eine Menge von [Attributen](attributes) oder [Konzepten](combinatedConcepts) aus, welche in einem direkten Widerspruch zueinander stehen. Diese können 

### Service-URL

```
http://[server]:[port]/NksService/rest/v2/inference/c
```

### Beispiel-Anfrage:

Existieren in einem Pflegeplan oder einer sonstigen Kollektion von Daten die Konzepte
*UA4692 (Beeinträchtigung des Ultrakurzzeitgedächtnis)*, 
*UA1773 (Wechseljahre / Klimakterium)*, und 
*BA349  (Pr(a)eputium)*, sowie die [Patientenmerkmale](Attributes) und *WeiblichGeschlecht_* und  *NeugeboreneAlter_* in einem Kontext, so könnte eine Abfrage an die Contradiction-Logik so aussehen:

```
{
  "attributes": [
    {
      "listIndex": 0,
      "cName": "NeugeboreneAlter_"
    },
    {
      "listIndex": 0,
      "cName": "WeiblichGeschlecht_"
    }
  ],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "UA4692",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "UA1773",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "BA349",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ]
}
```

Die [Antwort](Response) enthält eine Liste von Warnungen, die wie folgt ausgelesen werden können:

```
- BA349 und WeiblichGeschlecht_ stehen in Widerspruch.
- UA1773 und NeugeboreneAlter_ stehen in Widerspruch.
- UA4692 und NeugeboreneAlter_ stehen in Widerspruch.

```


