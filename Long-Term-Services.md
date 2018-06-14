Für den Benutzungskontext Langzeit-Pflege, bzw. Pflegeeinrichtungen (PE) stellt der NKS spezifische Services bereit, die ein System im Workflow der Anwendung des SIS-Bogens und einer für diese Zwecke angepassten Maßnahmenplanung unterstützt.

Aus dem im SIS-Bogen erfassten Texten geführten Interview wird mittels NLP Klassifiziert, ob eines der zur Erfassenden Risiken (Dekubitus, Sturz, Inkontinenz, Schmerz, Ernährung) für eine Bewohnerin wahrscheinlich ist:

```
http://[server]:[port]/NksService/rest/v2/lt/risk
```

In folgenden **Beispiel** wird der Text übermittelt: 
> Bewohnerin hat Demenz und geht unsicher.
 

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


```
http://[server]:[port]/NksService/rest/v2/lt/ltci
```

