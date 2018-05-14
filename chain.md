http://te0001.corp.atacama.de:22080/NksService/rest/v2/search/chain

Suche nach Interventionen, die mit dem Wort "Demenz" verbunden sind. Das Wort Demenz wird global gesucht (thing), Testfall **LE_002_00_01**:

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
  "text": "Demenz"
}
```

Suche nach Interventionen, die mit dem Wort "Endoskopisch" verbunden sind. Das Wort wird im Katalog der OPS gesucht , Testfall **LE_002_00_02**:

```
{
  "textContext": "OPS",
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
  "text": "Endoskopisch"
}
```


