**Access via GET-Service (Default-Konfiguration)**

Auf die Kataloge kann via definierter Abfragen (Access) zugegriffen werden, oder auch
über einen schneller Default-Zugriff über einen GET-Service. Dieser ist in [Get-Tree](get)
näher beschrieben.


http://[server]:[port]/NksService/rest/v2/get/[cat]

Beispiel Anfrage (Query-Test-Id: **ACC000**), Interventionen-Katalog:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/interventions

Beispiel Anfrage (Query-Test-Id: **ACC000**), Interventionen-Katalog, Element *IA123*:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/interventions/IA123

**Access via POST-Service (JSON-Based-Konfiguration)**

Anfrage-URL:
*http://[server]:[port]/NksService/rest/v2/access/element*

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
