![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Zugriff auf Inferenzen des NKS

Die Service-Klasse */inference* ermöglicht einen unmittelbaren Zugriff auf statistische und semantische Heuristiken, die dabei unterstützen können, komplexere Workflows zu generieren oder kleinere Teilaufgaben zu erfüllen. So lässt sich bestimmen, wie verwandt zwei Elemente zueinander sind, wie häufig sie im statistischen Mittel miteinander auftreten oder ob sie sich gegenseitig ausschließen.

## Use-Cases

```
Zuordnung einer Ursache oder Diagnose zu einem bereits erfassten Assessment.
Ordnen einer Menge pflegerischer Elemente nach Themen oder Ähnlichtkeit.
Suche nach bisher unentdeckten Korrelationen zwischen pflegerischen Aspekten.
Können zwei Elemente überhaupt gemeinsam auftreten oder schließen sie sich aus (z.B. HochaltrigAlter_ und Stillen_).
```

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

Aus zwei Mengen aus Elementen (In der Abbildung eine Menge von Buchstaben und eine von Zahlen) wird das karthesische Produkt (auch Kreuzprodukt genannt) gebildet. Zwischen diesen sich ergebenen Paaren (z.B. a und 3) werden je nach Modus gleichzeitige, bedingte (Element aus der Menge 1 unter der Bedingung des Elementes aus Menge 2) Wahrscheinlichkeit oder die semantische Überschneidung berechnet. Ergebnis ist eine Liste mit Paaren und deren gemeinsamen Wert (z.B. a, 4, 0.015). Die Werte für die Wahrscheinlichkeiten liegen zwischen stets zwischen 0 und 1.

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

### Service-URL

```
http://[server]:[port]/NksService/rest/v2/inference/c
```