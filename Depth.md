
**Beispiele**

[Test](get-test) GET000_00_00 (Abruf aller Interventionen und Interventionen-Strukturen als Liste.):

ACC003_00_01 Testet die Baum-Struktur, mit Tiefe:

```
{
  "order": "tree",
  "mode": 0,
  "depth": 1,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false
    },
    {
      "listIndex": 0,
      "cName": "InterventionStructure",
      "score": "0.0",
      "apenioStorno": false
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "IF432",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}

```


```
 root ResonseRoot (Response Root Element)
. I2.15 IF432 (Grenzen setzen)
.. I2.15.40 IA2503 (Verstöße gegen die (...) und deren Konsequenzen aufzeigen)
.. I2.15.35 IA2438 (Verbale Anzüglichkeiten zurückweisen)
.. I2.15.3 IA2436 (Beschimpfungen zurückweisen)
.. I2.15.14 IA2437 (Grundlose Anschuldigungen zurückweisen)
.. I2.15.1 IF438 (Beschimpfungen zurückweisen)
.. I2.15.2 IA2435 (Grundlose Anschuldigungen zurückweisen)
.. I2.15.29 IA2440 (Unerwünschten Körperkontakt zurückweisen)
.. I2.15.5 IA2533 (Beziehung zum Patienten / Bewohner klären)
.. I2.15.10 IA2439 (Distanzlose Kommunikation zurückweisen)
.. I2.15.32 IA2441 (Unzumutbare Sonderwünsche zurückweisen)
```