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
auf Interventionen bestimmter Struktur zugegriffen werden soll.

Die Methode ist ein Anwendungsspezifischer Spezialfall und kann bereits durch die Kombination einer [Katalogsuche](search) und strukturierten Abfragen für Interventionen
über [Access](access) oder [Proposal](proposal) besser abgebildet werden. 

Im Ltci ist es nicht möglich, bei der Freitextsuche Interventionen zu strukturieren oder Attribute anzufügen, da diese bei Eingabe eines Textes ignoriert werden.



```
http://[server]:[port]/NksService/rest/v2/lt/ltci
```

Beispiel einer Abfrage von Maßnahmen mit einem Suchtext (Test LTC000_00_0V):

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
