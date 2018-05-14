**Access via POST-Service (JSON-Based-Konfiguration)**

Anfrage-URL:
*http://[server]:[port]/NksService/rest/v2/access/element*

Beispiel-Anfrage (Query-Test-Id: **ACC001**):
```
{
  "template": {
    "listIndex": 0,
    "superType": "",
    "cat": "",
    "cName": "template",
    "label": "",
    "multiLabel": [
      ""
    ],
    "labelMap": {
      "de": ""
    },
    "score": "0.0",
    "apenioStorno": false
  },
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 0,
  "targetSet": [
    {
      "type": "entity",
      "listIndex": 0,
      "cName": "ApenioKatalog",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "type": "entity",
      "listIndex": 0,
      "cName": "ApenioKatalog",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```

Beispiel Anfrage (Query-Test-Id: **ACC002**):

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


