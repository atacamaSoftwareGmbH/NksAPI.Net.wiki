# Korrelation

Eine Korrelation beschreibt statistische Relation zwischen zwei oder mehreren Elementen, Merkmalen oder bestimmten Randdaten. Diese Relation nicht kausaler Art sein, sie kann über nicht bestimmbare Effekte vermittelt oder in manchen Fällen) auch rein zufälliger Natur sein.

Trotz möglicher Fehlschlüsse können diese Daten auch ohne Regression genutzt werden, um starke Effekte auf die Effizienz und Benutzerfreundlichkeit einer Software auszuüben. Besonders um sich seitlich im Pflegeprozess, also von Phänomen zu Phänomen zu bewegen, oder Ergebnislisten nach statistischer Relevanz zu sortieren ist diese Methode besonders gut geeignet.

## Use-Cases

>  Zeige mir relevante Assessments an, die bei ähnlichen Fällen auf dieser Station erfasst wurden.
>  Zeige mir nach Relevanz sortierte Interventionen, die in diesem Kontext (Station, Uhrzeit, Diagnose) als Ad-Hoc-
>  Leistungen dokumentiert werden könnten.
>  Welche pflegerischen Interventionen wurden in dieser Assessment Konstellation besonders häufig durchgeführt.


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


## Beispiele:


![corr](https://user-images.githubusercontent.com/31239752/40720409-e99710c8-6416-11e8-9e67-f77df1565152.png)
