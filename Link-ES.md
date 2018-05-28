Im Beispiel eines [Zugriff einen Expertenstandard](Access ES) wurde das Element "Einfluss durch Medikamente" UA6314 gefunden. Eine Möglich mit diesem Element weiter zu arbeiten ist, diese als Kontextinformation zu nutzen und [Interventionen](Interventionen) mit dem Service [Link](link) abzurufen, die zu dieser Ursache UND dem Expertenstandard [Sturzprophylaxe](Sturzprophylaxe) passen:

```
{
  "order": "list",
  "mode": 0,
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ESStu"
      ]
    },
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ESStu"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "InterventionStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "UA6314",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```