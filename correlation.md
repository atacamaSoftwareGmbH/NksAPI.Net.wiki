# Korrelationen (correlations)

Eine Korrelation beschreibt eine statistische Relation zwischen zwei oder mehreren Elementen, Merkmalen oder bestimmten Randdaten. Diese Relation kann nicht-kausaler Art sein, sie kann über nicht bestimmbare Effekte vermittelt oder in manchen Fällen auch rein zufälliger Natur sein.

Trotz möglicher Fehlschlüsse können diese Daten auch ohne Regression genutzt werden, um starke Effekte auf die Effizienz und Benutzerfreundlichkeit einer Software auszuüben. Besonders um sich seitlich im Pflegeprozess, also von [Phänomen](Phänomene) zu Phänomen zu bewegen, oder Ergebnislisten nach statistischer Relevanz zu sortieren ist diese Methode besonders gut geeignet.

## Use-Cases

>  Anzeige von relevanten Assessments, die bei ähnlichen Fällen auf dieser Station erfasst wurden. <br/>
>  Anzeige von nach Relevanz sortierten Interventionen, die in diesem Kontext (Station, Uhrzeit, Diagnose) als Ad-Hoc-
>  Leistungen dokumentiert werden könnten.<br/>
>  Anzeige von pflegerischen [Interventionen](Interventionen), die in dieser Assessment-Konstellation besonders häufig durchgeführt wurden.

![corr](https://user-images.githubusercontent.com/31239752/40720409-e99710c8-6416-11e8-9e67-f77df1565152.png)

## Service-URL

```
http://[server]:[port]/NksService/rest/v2/search/correlation
```

## Service-Spezifikationen

|Modus|Logik|Beschreibung|
|:----|:----|:-----------|
|0    | DEFAULT   |	Kombination aller Korrelationen (empfohlen) |
|1    | CORE      |	Semantische Korrelationen |
|2    | BAYES     |	Statistische Korrelationen |


## Code-Beispiele:

Bei einem Patienten mit "Offene Reposition der Wirbelsäule mit Osteosynthese":

```
{
  "mode": 0,
  "depth": 30,
  "deprecated": false,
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
      "cName": "UA4351",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
Die Ergebnisliste (hier auf 30 Einträge beschränkt) ordnet relevante [Interventionen](Interventionen) nun nach Korrelation an, beginnend mit der höchsten (P(IA1150|UA4351, context, data) = 0.52....):
```
0.5211912943871706 I2.4.6.12.30 IA1150 (Zu wirbelsäulengerechtem Aufsetzen anleiten)
0.49914529914529915 I1.7.12.5.55 IA503 (Wirbelsäulengerechtes Aufsetzen trainieren)
0.4685990338164251 I2.2.12.3.33 IA996 (Zum wirbelsäulengerechten Aufsetzen beraten)
0.4221105527638191 I5.21.12.15.8 IA2681 (Bei der stabilisierenden Lagerung im Bett unterstützen)
0.40718562874251496 I5.24.14.15.8 IA2682 (Stabilisierende Lagerung im Bett vollständig übernehmen)
0.4069767441860465 I5.24.14.14.2 IA1999 (Drehen / Lagern (en bloc) vollständig übernehmen)
0.39766081871345027 I5.21.12.14.2 IA1694 (Beim Drehen (en bloc) unterstützen)
0.3958333333333333 I5.21.12.2.2 IA1686 (Bei der angemessenen Lagerung zur Nahrungsaufnahme unterstützen)
0.39473684210526316 I2.4.35.28 IA1128 (Zur Thromboseprophylaxe anleiten)
0.375 I5.21.14.60.11 IA3520 (Beim Transfer von der Toilette / dem Toilettenstuhl unterstützen)
0.36633663366336633 I2.4.6.6.30 IA1154 (Zu venösen Rückstrom fördernder Gymnastik anleiten)
0.3534136546184739 I5.24.2.9 IA3297 (Patienten / Bewohner Urinflasche anlegen vollständig übernehmen)
0.35135135135135137 I5.24.14.2.3 IA1967 (Flachlagerung vollständig übernehmen)
0.3333333333333333 I5.24.14.2.1 IA1963 (Angemessene Lagerung zur Nahrungsaufnahme vollständig übernehmen)
0.3316582914572864 I4.3.18.28 IA2679 (Stabile Sitzposition überprüfen)
0.3277310924369748 I4.3.18.12 IA1608 (Lagerung auf Druckgefährdung überprüfen)
0.313588850174216 I4.3.25.35 IA1568 (Risiko der Thromboseentstehung einschätzen)
0.311787072243346 I2.4.6.5.28 IA2855 (Zur Lage- bzw. Positionsveränderung im Bett anleiten)
0.30666666666666664 I5.21.14.17 IA2677 (Bei Herstellung einer stabilen Sitzposition unterstützen)
0.2916666666666667 I4.3.25.20 IA1569 (Risiko der Pneumonieentstehung einschätzen)
0.28431372549019607 I5.24.14.4.14 IA1970 (Lagerung im Spezialbett vollständig übernehmen)
0.27205882352941174 I2.4.6.12.3 IA1155 (Zum Aufstehen / Hinsetzen anleiten)
0.27177700348432055 I5.21.2.9 IA2314 (Bei der Benutzung der Urinflasche unterstützen)
0.2689075630252101 I5.21.14.1 IA3150 (Beim Aufsetzen/Aufstehen unterstützen)
0.26778242677824265 I2.4.35.5 IA1129 (Zur Dekubitusprophylaxe anleiten)
0.25380710659898476 I5.24.14.9.3 IA1946 (45° Oberkörperhochlagerung vollständig übernehmen)
0.25 I5.24.14.4.4 IA1974 (90° Lagerung links vollständig übernehmen)
0.2471264367816092 I5.24.2.7 IA2847 (Patienten / Bewohner  Steckbecken unterschieben vollständig übernehmen)
0.2468354430379747 I5.21.12.4.21 IA1636 (Bei der Rückenlagerung unterstützen)
0.24615384615384617 I5.21.12.9.6 IA1650 (Bei der 90° Oberkörperhochlagerung unterstützen)
```


