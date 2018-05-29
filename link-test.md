Randomisierter Test-Typ.

**Kontext 1 Element, Ziel Intervention, Modus 0 (default) (ACC000_00_VV)**

Beispiel (Bösartige Tumore der Tonsillen):

```
{
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 0,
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
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "UA1324",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```

**Kontext 3 Elemente, Ziel Intervention, Modus 0 (default) (ACC001_00_VV)**

Beispiel (Schleimhaut des Stomas ist mäßig gerötet, zeigt Bläschen und nässt,
Totale Kolektomie und Proktokolektomie, Unterbauch):

```
{
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 0,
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
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "PC3138",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "BA101",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "UA4087",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```


**Kontext 3 Elemente, Ziel Intervention, Modus 1 (strict) (ACC002_00_VV)**

Beispiel (Beeinträchtigte Orientierung, Führt teilweise einfache Positionswechsel des Körpers und der Beine durch, Untere Extremitäten):


```
{
  "mode": 1,
  "lang": "de",
  "returnLang": "de",
  "depth": 0,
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
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "PC1111",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "UA4704",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "BA304",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```

**Kontext Diagnose (ICD), Ziel Intervention, Modus 0 (default) (ACC003_00_VV)**

Beispiel (T22.40 Verätzung nicht näher bezeichneten Grades der Schulter und des Armes, ausgenommen Handgelenk und Hand: Teil nicht näher bezeichnet):

```
{
  "mode": 1,
  "lang": "de",
  "returnLang": "de",
  "depth": 0,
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
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "T22.40",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```




