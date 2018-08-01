# Browsen in Katalogen via Access

![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

## Use-Case (Beispiel)

>  Anzeige des Katalogs der Körperorte als Ebenen eines Baumes, in dem jedes Element nur dann angezeigt werden soll, wenn es als Lokalisation für eine Wunde in Betracht kommen kann.

![browse_catalog](https://user-images.githubusercontent.com/31239752/43395335-06267172-93fe-11e8-9a1b-27efecfcecfa.PNG)

Im Abschnitt [Suchtiefe (Depth)](Depth) wird beschrieben, wie die Ergebnismengen über das Attribute *depth* eingeschränkt werden können. Kombiniert man *depth=1* mit dem Attribut
*order=tree* in einer [Abfrage (Query)](Query), kann man sich in der [Kataloge](TargetSet) des NKS Ebene für Ebene entlang hangeln, ohne den gesamten Katalog auf einen Schlag zu laden. Dynamisch kann für jede Anfrage spezifiziert werden, welche Eigenschaften ein Element haben muss, um in das Ergebnis zu gelangen.

## Code-Beispiel

Für den oben genannten Fall wird auf den Katalog [Körperorte](Körperorte) zurückgegriffen. Abgefragt werden sollen solche [Körperteile](Körperorte), die für die Wunddokumentation relevant sind, sich also zum Beispiel an der Oberfläche des menschlichen Körpers befinden. *WoundStructure* in ein [Strukturelement](structures), welches ausdrückt, dass ein Element für die Wunddokumentation relevant ist. Diese Eigenschaft kann dem TargetSet *KoerperOrdner* für die Blattelemente angefügt werden. Der Service, der angesprochen werden muss, ist [Access (POST)](access), die Abfrage lautet wie folgt:

```
{
  "order": "tree",
  "mode": 0,
  "depth": 1,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "KoerperOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "WoundStructure"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```

### Ergebnis für Ebene 1: 
```
. B7 BF81 (Körper)
. B6 BF90 (Nerven)
. B3 BF77 (Schultergürtel und obere Extremitäten)
. B4 BF78 (Beckengürtel und untere Extremitäten)
. B2 BF76 (Körperstamm)
. B0 BF84 (Keine Relevanz)
. B1 BF75 (Kopf)
. B5 BF79 (Blutgefäße und Lymphe)

```

Der Benutzer hat vielleicht BF81 am Frontend ausgewählt, also "Körper" als nächste Kategorie, in die er vordringen möchte. Die Targets ändern sich in der folgenden Abfrage nicht, lediglich das Wurzelelement muss durch
BF81 ersetzt werden:

```
{
  "order": "tree",
  "mode": 0,
  "depth": 1,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "KoerperStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "KoerperOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "WoundStructure"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "BF81",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```

### Ergebnis für Ebene 2 (Liste mit Kategorien und Körperorten unter dem Element BF81):

```
. B7 BF81 (Körper)
.. B7.1 BF73 (Körperseite)
.. B7.8 BA300 (Muskulatur)
.. B7.3 BA296 (Gesamter Körper)
.. B7.4 BA297 (Oberkörper)
.. B7.5 BA298 (Unterkörper)
.. B7.10 BA294 (Gelenke)
.. B7.15 BA295 (Haut)
.. B7.2 BF74 (Extremitäten)
```
Eine Darstellung einer Ebene als *list* ist ebenso möglich wie auch Abfragen, die zum Beispiel nur die (direkten) Blätter einer Kategorie anfordern. Hier muss nur das [TargetSet](TargetSet) *KoerperStructure* aus der Query entfernt werden, damit ausschließlich Blätter angezeigt werden.

## Anwendungs-Beispiele (in einem Frontend)

Darstellung des Körperort-Katalogs mit deutschen Labels und ID in der NKS-Worksuite:

![browse_korper_software](https://user-images.githubusercontent.com/31239752/43395539-bd638c58-93fe-11e8-8e23-adcda0e119e6.PNG)

Darstellung mit deutschen und lateinischen Labels in einer älteren Version der Software apenio®:

![browse_korper_software_2](https://user-images.githubusercontent.com/31239752/43395625-fb684a3e-93fe-11e8-90d9-a6ec317eb60d.PNG)
