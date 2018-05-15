Jedes Element im NKS bildet einen Knotenpunkt in einem semantischen Netz. Ausgehend von diesem Knoten können beliebig viele Verbindungen zu Daten oder anderen Elementen bestehen. Damit nur der Teil des Knotens an den Client übertragen wird, der im Kontext der Verwendung des Elements interessiert, können einer Abfrage ein Template angefügt werden. Dieses spezifiziert, welche Verbindungen übertragen werden sollen.

Wird kein Template übergeben, so greift das System auf ein Default-Template zurück. Dieses ist variabel und kann sich über die Versionen hinweg entwickeln. Daher ist die Verwendung eines spezifischen Templates zu empfehlen. 

Beispiele für Templates in Java und C# finden sich auch unter https://github.com/atacamaSoftwareGmbH.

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
