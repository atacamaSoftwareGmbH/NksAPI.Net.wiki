# Services für Langzeitpflege/Pflegeeinrichtungen (PE)

Für den Benutzungskontext Langzeit-Pflege, bzw. Pflegeeinrichtungen (PE) stellt der NKS spezifische Services bereit, die ein System im Workflow der Anwendung des SIS-Bogens und einer für diese Zwecke angepassten Maßnahmenplanung unterstützt.

## Risikoanalyse (Risk)

Aus dem im SIS-Bogen erfassten Texten geführten Interview wird mittels NLP Klassifiziert, ob eines der zur Erfassenden Risiken (Dekubitus, Sturz, Inkontinenz, Schmerz, Ernährung) für eine Bewohnerin wahrscheinlich ist:

```
http://[server]:[port]/NksService/rest/v2/lt/risk
```

In folgenden **Beispiel** wird ein Text übermittelt, der eine Beobachtung durch die Pflegekraft ausdrückt:

> Bewohnerin hat Demenz und geht unsicher.

Als Abfrage kann dieser Text nun an den NKS übermittelt werden:

```
{
  "mode": 0,
  "depth": 0,
  "deprecated": false,
  "targetSet": [],
  "attributes": [],
  "combinatedConcept": [],
  "text": "Bewohnerin hat Demenz und geht unsicher."
}
```

Der NKS gibt drei Treffer zurück, die den Schwellenwert (field.sis.risk.riskthreshold) überschritten haben und somit als Risiko klassifiziert wurden:

```
'Sturz_' (100.0685586428482) 
'Inkontinenz_' (100.02464020399681)
'Fehlernährung_' (100.00353729240959)
```

## SIS-spezifische Maßnahmenplanung (Ltci)

Die Komplexe Methode Ltci kombiniert eine Eine Freitext-Suche in Interventionen
(Wenn ein Suchtext übergeben wird) und einen Correlation-Poposal, wenn ohne Suchtext
auf Interventionen bestimmter [Struktur](structures) zugegriffen werden soll. Letztere wird mit einem Element aus den SIS-Bereichen beschrieben und in der Ausgabe, sofern ML aktiv ist, nach Relevanz geordnet.

Die Methode ist ein Anwendungsspezifischer Spezialfall und kann bereits durch die Kombination einer [Katalogsuche](search) und strukturierten Abfragen für Interventionen
über [Access](access) oder [Korrelationen (correlation) genauer abgebildet werden. 

Im Ltci ist es nicht möglich, bei der Freitextsuche Interventionen zu strukturieren oder Attribute anzufügen, da diese bei Eingabe eines Textes ignoriert werden.


```
http://[server]:[port]/NksService/rest/v2/lt/ltci
```

**Beispiel** einer Abfrage von Maßnahmen mit einem Suchtext (Test LTC000_00_0V):

```
{
  "mode": 0,
  "depth": 0,
  "deprecated": false,
  "text": "am Bett"
}
```

Der Suchtext lautet "am Bett" die ersten 10 Ergebnisse (geordnet nach Score) könnten folgendermaßen aussehen:

```
0.0913  IA3390 (Sichern von Bremsen am Nachttisch, Rollstuhl und/oder Bett)
0.2541  IA2033 (Transfer Bett / Sessel / Bett unter Einsatz von Hilfsmitteln vollständig übernehmen)
0.1012  IA1759 (Beim Bett herrichten unterstützen)
0.0918  IA166 (Genitalspülungen im Bett durchführen)
0.0698  IA2059 (Bett herrichten vollständig übernehmen)
0.0712  IA3249 (Teilkörperwäsche im Bett unterstützen)
0.0355  IA3031 (Mikromobilisation im Bett unterstützen)
0.0676 IA292 (Matratze oder Bett wechseln)
0.0528  IA3208 (Ergänzende Teilkörperwäsche im Bett übernehmen)
0.0442  IA2135 (Auffangmatratze vor das Bett legen)

```

**Beispiel** einer Abfrage von Maßnahmen im SIS-Bereich Wohnen (Test LTC001_00_0V):

```
{
  "mode": 0,
  "depth": 0,
  "deprecated": false,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "SIS6Wohnen_"
      ]
    }
  ],
  "text": ""
}
```

Die Interventionen sind zum Einen dem Bereich *SIS6Wohnen_* zugeordnet, entsprechen also mindestens dieser [Struktur](structures). Weiterhin werden diese (soweit das ML-Modul aktiv ist) nach ihrer statistischen Relevanz angeordnet. Eine Ergebnisliste könnte wie folgt aussehen:

```
IA2269 (Schutzkleidung bei Betreten / Verlassen des Zimmers, der Wohnung an- / ausziehen)
IA614 (Bettwäsche teilweise wechseln)
IA615 (Bettwäsche vollständig wechseln)
IA324 (Schutzkleidung und Handschuhe bereitstellen)
IA2133 (Klingel erklären und erreichbar hinlegen)
IA1536 (Einhaltung der Hygienemaßnahmen kontrollieren)
IA2059 (Bett herrichten vollständig übernehmen)
IA292 (Matratze oder Bett wechseln)
IA2797 (Zimmer des Verstorbenen angemessen herrichten)
IA1759 (Beim Bett herrichten unterstützen)
```

In der Planung wird zwischen Interventionen der Grundpflege und solchen der Behandlungspflege unterschieden. nach Relevanz sortierte Interventionen aus
letzerem Bereich können folgendermaßen angefragt werden (Test LTC002_00_01):

````
{
  "mode": 0,
  "depth": 0,
  "deprecated": false,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "BehandlungPflege_"
      ]
    }
  ],
  "text": ""
}
```

Die Antwort für die relevantesten 10 Interventionen könnte dann folgende Elemente enthalten:

```
0.0336 IA82 (Puls messen)
0.0297 IA85 (Temperatur messen)
0.0289 IA83 (Vitalzeichen messen)
0.0220 IA1 (Infusion verabreichen)
0.0196 IA1472 (Infusionsgabe überwachen)
0.0177 IA617 (Infusionsflasche wechseln)
0.0164 IA103 (Blutzucker messen)
0.0146 IA334 (Medikamente stellen)
0.0145 IA97 (Körpergewicht messen)

```

