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

```
http://[server]:[port]/NksService/rest/v2/lt/ltci
```

