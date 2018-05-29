```
. B7 BF81 (Körper)
. B6 BF90 (Nerven)
. B3 BF77 (Schultergürtel und obere Extremitäten)
. B4 BF78 (Beckengürtel und untere Extremitäten)
. B2 BF76 (Körperstamm)
. B0 BF84 (Keine Relevanz)
. B1 BF75 (Kopf)
. B5 BF79 (Blutgefäße und Lymphe)

```


Ebene 1: Der Benutzer hat BF81 ausgewählt, also "Körper" als nächste Kategorie. Die Targets ändern sich in der folgenden Abfrage nicht, lediglich das Wurzelelement ist nun
BF81.

```
{
  "order": "tree",
  "mode": 0,
  "depth": 1,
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
      "structures": [
        "WoundStructure"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "BF81",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
