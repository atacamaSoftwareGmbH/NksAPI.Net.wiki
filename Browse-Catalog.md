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
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```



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

Antwort für die Ebene 1: Liste mit Kategorien und Körperorten unter BF81.

```
. B7 BF81 (Körper)
.. B7.1 BF73 (Körperseite)
.. B7.8 BA300 (Muskulatur)
.. B7.3 BA296 (Gesamter Körper)
.. B7.4 BA297 (Oberkörper)
.. B7.5 BA298 (Unterkörper)
.. B7.10 BA294 (Gelenke)
.. B7.15 BA295 (Haut)
.. B7.2 BF74 (Extremitäten)
```
