# Zugriff (Access) über POST

(Die Beschreibung von Access via [Get-Tree](get) befindet sich [hier](get))



## Anfrage-URL:

```
http://[server]:[port]/NksService/rest/v2/access/element
```

## Spezifikationen der Anfrage:

|Modus|Logik|Beschreibung|
|:----|:----|:-----------|
|0    | DEFAULT | Standard-Access-Methode |
|1    | EQ|	equivalente [Apenio-Objekte](apenio-targets), falls vorhanden |


## Code-Beispiele:

**Anfrage des Elementes 'IA236 (Kommunikator anbieten)' als einfachste Form des Zugriffs.**<br/> 
Es wird die ID übergeben und ohne Angabe einer bestimmte [Zielmenge](apenio-targets) angefragt. Ist der Konzeptname eindeutig einem Element zuzuordnen, wird dieses Element zurückgegeben. In dieser Form hat die Anfrage die Eigenschaft *ignore Deprecation*, das heißt, dass auch auf veraltete Elemente zugegriffen werden kann:

```
{
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "IA236 ",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ]
}
```

**Beispiel Anfrage Körperorte-Katalog**<br/>
Angefragt wird der [Körperorte-Katalog](Körperorte) von apenio (KoerperStructure, KoerperOrdner).
Zielmenge sind Elemente (Körperorte) und Ihre [Struktur-Elemente](Structures) (Structures oder Ordner):

```
{
  "mode": 0,
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "KoerperOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```


**Beispiel Anfrage Körperorte-Katalog**<br/>
Angefragt wird der [Körperorte-Katalog](Körperorte) von apenio (KoerperStructure, KoerperOrdner).
Zielmenge sind Elemente (Körperorte) und Ihre [Struktur-Elemente](Structures) (Structures oder Ordner).
Struktur-Set ist *WoundStructure* und Ausgabesprache ist *Latein*:
```
{
  "mode": 0,
  "lang": "la",
  "returnLang": "la",
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "WoundStructure"
      ]
    },
    {
      "listIndex": 0,
      "cName": "KoerperOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "WoundStructure"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
**Beispiel Anfrage Interventions-Katalog**<br/>
Angefragt wird der [Interventionen-Katalog](Interventionen) von apenio (InterventionOrdner).
Zielmenge sind Elemente (InterventionOrdner).
Es soll zur Akutpflege und einem Expertenstandard angehören, ist in *deutsch* bezeichnet und  dem Element Mobilisieren (IF760) zugeordnet sein.

```
{
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "AkutPflege_",
        "ExpertenstandardOrdner"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "IF760",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}

```

## Zugriff auf Äquivalente Konzepte

Der OPS *5-782.4q Partielle Resektion mit Kontinuitätsdurchtrennung und mit Wiederherstellung der Kontinuität : Fibulaschaft* bildet eine äquivalente Klasse zu einem [Apenio-Element](Apenio targets) und wird in den Funktionen des NKS verwendet, wie die pflegerische Ursache *UA4239*. Um ein Äquivalent anzuzeigen, wird der *mode=1* gesetzt, so dass nicht auf das Element selbst, sondern auf seine Entsprechung aus [apenio](apenio-targets) zugegriffen werden kann, falls vorhanden. Existiert keine Entsprechung, so bleibt die Ergebnismenge [leer](empty-response), eine Query folgendermaßen aussehen:

```
{
  "mode": 1,
  "depth": 0,
  "deprecated": false,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "ApenioKatalog",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "5-782.4q",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
 
Die Antwort enthält genau ein Element, das entsprechende Element mit der ID *UA4239*:

```
UA4239 (Exzision und Resektion von erkranktem Knochengewebe)
```


