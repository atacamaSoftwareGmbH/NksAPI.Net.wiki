**Beispiel: Suche in Ordnern und Zugriff auf die Ergebnisse als Baum**

Der erste Zugriff erfolgt auf den Service [Katalog-Search](search). Die Query definiert über das [Target](TargetSet) InteventionOrdner, dass Strukturelemente im Bereich Interventionen gesucht werden soll. Als Text wird "Sonden" übergeben:

```
{
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 100,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [],
  "combinatedConcept": [],
  "text": "Sonden"
}
```

Das Ergebnis könnte anschließend diese Elemente enthalten:

```
0 I4.3.32 IF526 (Sonden)
1 I1.10.16 IF26 (Sonden)
2 I1.14.12 IF40 (Redon / Drainagen / Sonden)
3 I1.15.3 IF48 (Katheter, Sonden, Drainagen spülen)
4 I2.2.14.3 IF555 (Beratung zu Pumpen und Sonden)
5 I1.15.6 IF49 (Katheter, Sonden, Drainagen pflegen / reinigen)
6 I1.1.4.1 IF25 (Sondenkost)
```
