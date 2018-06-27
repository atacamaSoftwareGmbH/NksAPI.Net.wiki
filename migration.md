# Migration V1 auf V2 

**Dieser Abschnitt beschreibt die Migration der Servicestruktur bis NKS Version 1.7.x auf die Version NKS 1.8 (Service Version 2)**

Eine ausführliche Dokumentation der Services befinden sich in diesem Wiki [home](home).

Mit der NKS Version 1.8 erfolgt der Release des REST-Interface V2. Alle Services, die über die Schnittstelle bin Version 1.7.6 genutzt wurden, werden weiterhin unterstützt. Sie sind jedoch ebenfalls in der Version 2 (V2) vorhanden. Es wird empfohlen, V2 zu nutzen.

Für einige Services ergeben sich Änderungen in der Auswertung der Anfrage (Semantische Veränderungen). 

Migrationsübersicht (nur POST):
http://[server]:[port]/NksService/rest


| V1 | V2 | Semantic Change |
| -------- | -------- |-------- |
| /search          | /v2/search/catalog      | yes |
| /probabilities   | /v2/inference/p        | no |
| /contradictions  | /v2/inference/c        | no |
| /ltci            | /v2/lt/ltci            | no |
| /risk            | /v2/lt/risk            | no |
| /ahi             | /v2/search/ahi         | no |  
| /quip            | /v2/search/correlation  | yes |
| /proposal        | /v2/search/proposal     | yes |
| /access/trigger/consistence        | /v2/trigger/content/reload     | no|

**Migration des Service *search* **

Die Suche "catalog" unterscheidet sich wesentlich von der semantischen Suche "search". Letztere war bis zur NKS Version 1.7.x einzige Suchfunktion auf Kataloge. Sie entspricht in der V2 dem /correlation Service im modus=0.

**Migration des Service QuiP (Quick-Planning)**

Beispiel **LE_002_05_00** ruft Interventionen auf, die mit dem Begriff "beraten" zusammenhängen. **mode = 0** entspricht der direkten Umleitung auf den /quip Service der
Version 1.

Das Template in dieser Abfrage enthält das Feld: **targetsOfShape**, die von der Applikation apenio verwendet wird. Mit der V2 werden alle Rückgabe-Objekte über ein
Template beschrieben.

```
{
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
    "targetsOfShape": []
  },
  "mode": 0,
  "depth": 35,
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
  "text": "beraten"
}

```

