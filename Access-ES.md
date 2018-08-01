![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Zugriff auf Expertenstandards

Hier wird der Zugriff auf [Expertenstandards](Expertenstandard-workflows) beschrieben.

## Code-Beispiele

Einen Zugriff auf die Liste mit Expertenstandards ermöglicht ein [Access](access) mit folgender Query:

```
{
  "order": "list",
  "mode": 0,
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "ExpertenstandardOrdner",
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

Die Liste der Expertenstandards könnte wie in folgender Tabelle dargestellt aussehen. Der cName eines Expertenstandard kann dann z.B. als [Strukturelement](structures) verwendet werden, um [Kataloge](TargetSet) oder ihre Teilmengen nach Expertenstandards allgemein oder speziellen Standards zu filtern:

|cName|Label|Infos|
|:----|:----|:----|
|ExpertenstandardOrdner |Expertenstandard|Link|
|ESPhy                  |[Expertenstandard Förderung der physiologischen Geburt](Geburt) | Link|
|ESDek                  |[Expertenstandard Dekubitusprophylaxe](Dekubitusprophylaxe) | Link|
|ESMob                  |[Expertenstandard Förderung der Mobilität](Mobilität) | Link|
|ESSch                  |[Expertenstandard Schmerzmanagement bei chronischen nicht-malignen Schmerzen](Schmerzchronisch) | Link|
|ESWun                  |[Expertenstandard Pflege von Menschen mit chronischen Wunden](Chronische wunden) | Link|
|ESAku                  |[Expertenstandard Schmerzmanagement bei akuten Schmerzen](Schmerzakut) | Link|
|ESKon                  |[Expertenstandard Förderung der Harnkontinenz in der Pflege](Harnkontinenz) | Link|
|ESStu                  |[Expertenstandard Sturzprophylaxe](Sturzprophylaxe) | Link|
|ESEnt                  |[Expertenstandard Entlassungsmanagement](Entlassungsmanagement) | Link|
|ESErn                  |[Expertenstandard Ernährungsmanagement zur Sicherung und Förderung der oralen Ernährung in der Pflege](Ernährungsmanagement) | Link|



Diese Query für [Access](access) greift auf Ursachen zu, die für den Expertenstandard [Sturzprophylaxe](Sturzprophylaxe) relevant sind.
```
{
  "order": "list",
  "mode": 0,
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "UrsacheStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ESStu"
      ]
    },
    {
      "listIndex": 0,
      "cName": "UrsacheOrdner",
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
      "cName": "UrsacheStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
Nimmt ein Patient Medikamente, so kann an den NKS eine Anfrage gestellt werden, ob und wenn ja welche Ursache einen Expertenstandard betrifft, wenn "Medikamente" als Text im Ursachenkatalog eingegeben wird:

```
{
  "order": "list",
  "template": {
    "listIndex": 0,
    "superType": "",
    "cat": "",
    "dom": "",
    "cName": "template",
    "uri": "template",
    "label": "",
    "multiLabel": [
      ""
    ],
    "labelMap": {
      "de": ""
    },
    "score": "",
    "signature": "",
    "parentSignature": "",
    "apenioStorno": false,
    "structures": []
  },
  "mode": 0,
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "UrsacheStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ExpertenstandardOrdner"
      ]
    },
    {
      "listIndex": 0,
      "cName": "UrsacheOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ExpertenstandardOrdner"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "UrsacheStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": "Medikamente"
}
```

Die Antwort des NKS könnte folgendermaßen aussehen.
```
{
  "warnings": [],
  "folders": [
    {
      "type": "entity",
      "listIndex": 0,
      "superType": "UF377",
      "cat": "UrsacheOrdner",
      "dom": "http://www.apenio.atacama.de/ta#",
      "cName": "UA6314",
      "uri": "http://www.apenio.atacama.de/ta#UA6314",
      "label": "Einfluss durch Medikamente",
      "multiLabel": [
        "Einfluss durch Medikamente"
      ],
      "labelMap": {
        "de": "Einfluss durch Medikamente"
      },
      "score": "8.538886",
      "signature": "U5.1.1.70",
      "parentSignature": "U5.1.1",
      "apenioStorno": false,
      "structures": [
        "PopPflege_",
        "ESStu",
        "C4cPflege_",
        "LangzeitPflege_",
        "RehaPflege_",
        "AkutPflege_",
        "ExpertenstandardOrdner"
      ]
    }
  ],
  "requestFormat": "XML",
  "template": {
    "listIndex": 0,
    "superType": "",
    "cat": "",
    "dom": "",
    "cName": "template",
    "uri": "template",
    "label": "",
    "multiLabel": [
      ""
    ],
    "labelMap": {
      "de": ""
    },
    "score": "",
    "signature": "",
    "parentSignature": "",
    "apenioStorno": false,
    "structures": []
  }
}
```
Durch das Definieren eines [Templates](Templates), durch das Strukturelemente ausgegeben werden soll, kann nun direkt abgelesen werden, welchen Expertenstandard die Ursache UA6314 betrifft.



