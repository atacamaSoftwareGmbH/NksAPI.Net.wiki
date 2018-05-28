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
|ESPhy                  |Expertenstandard Förderung der physiologischen Geburt | Link|
|ESDek                  |Expertenstandard Dekubitusprophylaxe | Link|
|ESMob                  |Expertenstandard Förderung der Mobilität | Link|
|ESSch                  |Expertenstandard Schmerzmanagement bei chronischen nicht-malignen Schmerzen | Link|
|ESWun                  |Expertenstandard Pflege von Menschen mit chronischen Wunden | Link|
|ESAku                  |Expertenstandard Schmerzmanagement bei akuten Schmerzen | Link|
|ESKon                  |Expertenstandard Förderung der Harnkontinenz in der Pflege | Link|
|ESStu                  |Expertenstandard Sturzprophylaxe | Link|
|ESEnt                  |Expertenstandard Entlassungsmanagement | Link|
|ESErn                  |Expertenstandard Ernährungsmanagement zur Sicherung und Förderung der oralen Ernährung in der Pflege | Link|



Diese Query für [Access](access) greift auf Ursachen zu, die für den Expertenstandard [Sturzprophylaxe](Sturzprophylaxe) relevante sind.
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
