# Zugriff (Access) über POST

**Access via GET-Service (Default-Konfiguration)**

Auf die Kataloge kann via definierter Abfragen (Access) zugegriffen werden, oder auch
über einen schneller Default-Zugriff über einen GET-Service. Dieser ist im Kapitel [Get-Tree](get) näher beschrieben.

**Access via POST-Service (JSON-Based-Konfiguration)**

Anfrage-URL:

```
http://[server]:[port]/NksService/rest/v2/access/element
```

|Modus|Logik|Beschreibung|
|:----|:----|:-----------|
|0    | DEFAULT | Standard-Access-Methode |
|1    | EQ|	equivalente [Apenio-Objekte](apenio-targets), falls vorhanden |

Beispiel Anfrage (Query-Test-Id: **ACC002**),
angefragt wird der Körperorte-Katalog von apenio (KoerperStructure, KoerperOrdner).
Zielmenge sind Elemente (Körperorte) und Ihre Struktur-Elemente (Structures, oder Ordner):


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


Beispiel Anfrage (Query-Test-Id: **ACC002_01**),
angefragt wird der Körperorte-Katalog von apenio (KoerperStructure, KoerperOrdner).
Zielmenge sind Elemente (Körperorte) und Ihre Struktur-Elemente (Structures, oder Ordner),
Struktur-Set ist *WoundStructure *und Ausgabesprache ist *Latein*:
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
Beispiel Anfrage (Query-Test-Id: **ACC003**),
angefragt wird der Interventionen-Katalog von apenio (InterventionOrdner).
Zielmenge sind Elemente (InterventionOrdner),
Es soll zur Akutpflege und einem Expertenstandard angehören, ist *deutsch* gelabelt, Untergeordnet soll es dem Element Mobilisieren (IF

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

**Equivalente Konzepte**


Der OPS *"5-782.4q Partielle Resektion mit Kontinuitätsdurchtrennung und mit Wiederherstellung der Kontinuität : Fibulaschaft"* wird in der Inferenz des NKS equivalent ausgewetet,
wie die pflegerische Ursache UA4239. Um das Equivalent abzufragen, wird der *mode=1* gesetzt, so dass nicht auf das Element selbst, sondern auf seine Entsprechung aus [apenio](apenio-targets) zugegriffen wird. Existiert keine Entsprechung, so bleibt die Ergebnismenge [leer](empty-response), eine Query folgendermaßen aussehen:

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
 
Die Antwort enthält genau ein Element, nämlich die entsprechende apenio-Ursache UA4239:

```
UA4239 (Exzision und Resektion von erkranktem Knochengewebe)
```


