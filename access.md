**Access via POST-Service (JSON-Based-Konfiguration)**

Anfrage-URL:
*http://[server]:[port]/NksService/rest/v2/access/element*

Beispiel Anfrage (Query-Test-Id: **ACC002**):
Spezifiziert wurde der Körperorte-Katalog von apenio (KoerperStructure, KoerperOrdner).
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

