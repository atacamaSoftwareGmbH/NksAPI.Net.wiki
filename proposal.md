![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Vorschläge / Service "Proposal"

Der Service Proposal ist ein komplexer Service, der eine Kombination aus mehreren Algorithmen der semantischen Suche vereint.

|Default-Parameter|Wert|Beschreibung|
|:----------------|:---|:-----------|
|MAX_WORD_COMBO|3|Maximale Anzahl der Wort-Vorschläge in einer kombinierten Abfrage|



**Adresse des Service:**
```
http://[server]:[port]/NksService/rest/v2/search/proposal

```

## Code-Beispiele

Suche nach Interventionen mit dem Text "Verband" im Interventionen Ordner.
```
{
  "textContext": "thing",
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 30,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [],
  "combinatedConcept": [],
  "text": "Verband"
}
```

Migration des AHI-Proposals auf Version 2:
*http://[server]:[port]/NksService/rest/v2/search/ahi*
Testfall **LE_002_00_04**
```
{
  "textContext": "thing",
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 30,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [],
  "combinatedConcept": [],
  "text": ""
}
```


