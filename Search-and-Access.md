![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Suche und Zugriff

In diesem Artikel werden Suche und Zugriff beschrieben.

## Code-Beispiele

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

Diese werden wiederum in eine weitere Abfrage übertragen, in der auf diese Ordner [zugegriffen](access) wird. Das Ergebnis soll als Baum dargestellt werden:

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
      "cName": "IF49",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "IF48",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "IF555",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "IF26",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "IF40",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "IF25",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "IF526",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```

Die Antwort enthält einen Baum mit den Ordnern aus der Suche, jetzt aufgeblättert mit Kindern, die alle Interventionen enthalten, die in den Bereich fallen.

```
root ResonseRoot (Response Root Element)
. I2.2.14.3 IF555 (Beratung zu Pumpen und Sonden)
.. I2.2.14.3.5 IA2746 (Zur Durchführung der parenteralen Flüssigkeitszufuhr beraten)
.. I2.2.14.3.30 IA2740 (Zur Verabreichung der Ernährung via Ernährungspumpe beraten)
.. I2.2.14.3.10 IA2741 (Zu Insulinpumpen beraten)
. I1.1.4.1 IF25 (Sondenkost)
.. I1.1.4.1.6 IA2996 (Sondenkost als Bolus (> 100ml / Gabe) verabreichen)
.. I1.1.4.1.1 IA54 (Sondenkost als Bolus verabreichen)
.. I1.1.4.1.2 IA55 (Sondenkost intermittierend verabreichen)
.. I1.1.4.1.3 IA56 (Sondenkost kontinuierlich verabreichen)
. I1.15.3 IF48 (Katheter, Sonden, Drainagen spülen)
.. I1.15.3.15 IA182 (Sonde spülen)
.. I1.15.3.3 IA2717 (Blasenverweilkatheter spülen)
.. I1.15.3.10 IA181 (Sengstaken- / Linton-Nachlas-Sonde mit Wasser / Eiswasser spülen)
.. I1.15.3.7 IA3125 (Drainage 3 spülen)
.. I1.15.3.6 IA2881 (Drainage 2 spülen)
.. I1.15.3.1 IA2718 (Blase anspülen und ausräumen)
.. I1.15.3.2 IA183 (Blasenverweilkatheter anspülen)
.. I1.15.3.5 IA184 (Drainage 1 spülen)
. I1.15.6 IF49 (Katheter, Sonden, Drainagen pflegen / reinigen)
.. I1.15.6.22 IA3458 (Periphere Venenverweilkanülenpflege (z. B. Viggo, Flexüle, Braunüle) durchführen)
.. I1.15.6.2 IA186 (Blasenverweilkatheterpflege durchführen)
.. I1.15.6.30 IA2267 (Tubuspflege durchführen)
.. I1.15.6.15 IA3457 (PCA-Versorgung durchführen)
.. I1.15.6.20 IA3456 (Periduralkatheterpflege durchführen)
.. I1.15.6.25 IA185 (Trachealkanüle reinigen)
. I1.10.16 IF26 (Sonden)
.. I1.10.16.8 IA67 (Magensonde legen)
.. I1.10.16.9 IA68 (Magensonde unter speziellen Bedingungen legen)
. I4.3.32 IF526 (Sonden)
.. I4.3.32.20 IA1566 (Ösophaguskompressionssonde kontrollieren)
.. I4.3.32.3 IA1564 (Ablauf der Sonde kontrollieren)
.. I4.3.32.10 IA1563 (Fixierung der Sonde kontrollieren)
.. I4.3.32.16 IA1562 (Lage der Sonde kontrollieren)
.. I4.3.32.5 IA1565 (Druck der Sengstaken-Sonde engmaschig kontrollieren)
. I1.14.12 IF40 (Redon / Drainagen / Sonden)
.. I1.14.12.4 IA144 (Drainage 2 kürzen)
.. I1.14.12.3 IA143 (Drainage 2 entfernen)
.. I1.14.12.9 IA2868 (Redon 2 entfernen)
.. I1.14.12.15 IA3500 (Drainage 3 entfernen)
.. I1.14.12.12 IA2871 (Redon 3 kürzen)
.. I1.14.12.16 IA3501 (Drainage 3 kürzen)
.. I1.14.12.11 IA2869 (Redon 3 entfernen)
.. I1.14.12.1 IA2882 (Drainage 1 entfernen)
.. I1.14.12.6 IA142 (Magensonde entfernen)
.. I1.14.12.7 IA145 (Redon 1 entfernen)
.. I1.14.12.2 IA2883 (Drainage 1 kürzen)
.. I1.14.12.8 IA146 (Redon 1 kürzen)
.. I1.14.12.10 IA2870 (Redon 2 kürzen)
```

