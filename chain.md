# Kettensuche ("chain search")

![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

## Service-URL
```
http://[server]:[port]/NksService/rest/v2/search/chain
```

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

![links](https://user-images.githubusercontent.com/31239752/40720372-c72118f4-6416-11e8-821f-3144d86d54a8.PNG)
