# Abbildung von einer Interventionssuche mit Textvorschlägen

# Beispiel aus Apenio
![2018-06-14 14_16_09-apenio teststation](https://user-images.githubusercontent.com/31239752/41413320-0652c7ca-6fe3-11e8-9a17-d1f4eae3741b.png)

## Zugriff auf den Service

```
http://{server}:{port}/NksService/rest/v2/search/proposal
```

## Abfrage als Query

```
{
  "order": null,
  "lang": "de",
  "depth": 10,
  "targetSet": [
    {
      "cName": "InterventionOrdner",
      "structures": [
        "AkutPflege_"
      ],
    },
    {
      "cName": "InterventionBundleOrdner",
      "structures": [
        "AkutPflege_"
      ],
    }
  ],
  "text": "Verba",
  "mode": 0,
  "deprecated": false
}
```

## Antwort der Anfrage

```
{
  "result": {
    "warnings": [],
    "folders": [
      {
        "type": "entity",
        "cName": "WordProposal",
        "label": "Verbandschere",
        "multiLabel": [
          "Verbandschere"
        ],
        "labelMap": {
          "de": "Verbandschere"
        }
      },
      {
        "type": "entity",
        "cName": "WordProposal",
        "label": "Verbandwechsel",
        "multiLabel": [
          "Verbandwechsel"
        ],
        "labelMap": {
          "de": "Verbandwechsel"
        }
      },
      {
        "type": "entity",
        "cName": "WordProposal",
        "label": "Umschlag",
        "multiLabel": [
          "Umschlag"
        ],
        "labelMap": {
          "de": "Umschlag"
        }
      },
      {
        "type": "entity",
        "superType": "IF132",
        "cat": "InterventionOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "IA627",
        "label": "Verband wechseln: Arterielle Kanüle",
        "multiLabel": [
          "Verband wechseln: Arterielle Kanüle"
        ],
        "labelMap": {
          "de": "Verband wechseln: Arterielle Kanüle",
          "DEP_EN": "change dressing: xxx",
          "DEP_FR": ""
        }
      },
      {
        "type": "entity",
        "superType": "IF132",
        "cat": "InterventionOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "IA632",
        "label": "Verband wechseln: OP Wunde",
        "multiLabel": [
          "Verband wechseln: OP Wunde"
        ],
        "labelMap": {
          "de": "Verband wechseln: OP Wunde",
          "DEP_EN": "change dressing: (operation) wound",
          "DEP_FR": ""
        }
      },
      {
        "type": "entity",
        "superType": "IF132",
        "cat": "InterventionOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "IA637",
        "label": "Verband wechseln: Drainage 1",
        "multiLabel": [
          "Verband wechseln: Drainage 1"
        ],
        "labelMap": {
          "de": "Verband wechseln: Drainage 1",
          "DEP_EN": "change dressing: drainage 1",
          "DEP_FR": ""
        }
      },
      {
        "type": "entity",
        "superType": "IF132",
        "cat": "InterventionOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "IA640",
        "label": "Verband wechseln: Uhrglasverband",
        "multiLabel": [
          "Verband wechseln: Uhrglasverband"
        ],
        "labelMap": {
          "de": "Verband wechseln: Uhrglasverband",
          "DEP_EN": "change dressing: xxx",
          "DEP_FR": ""
        }
      },
      {
        "type": "entity",
        "superType": "IF132",
        "cat": "InterventionOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "IA644",
        "label": "Verband wechseln: Trachealkanüle",
        "multiLabel": [
          "Verband wechseln: Trachealkanüle"
        ],
        "labelMap": {
          "de": "Verband wechseln: Trachealkanüle",
          "DEP_EN": "change dressing: tracheal cannula",
          "DEP_FR": ""
        }
      },
      {
        "type": "entity",
        "superType": "IF132",
        "cat": "InterventionOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "IA643",
        "label": "Verband wechseln: Tamponade",
        "multiLabel": [
          "Verband wechseln: Tamponade"
        ],
        "labelMap": {
          "de": "Verband wechseln: Tamponade",
          "DEP_EN": "change dressing: xxx",
          "DEP_FR": ""
        }
      },
      {
        "type": "entity",
        "superType": "IF594",
        "cat": "InterventionOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "IA3198",
        "label": "Beim Transfer von Sitzposition zu Sitzposition anleiten (verbal / manuell)",
        "multiLabel": [
          "Beim Transfer von Sitzposition zu Sitzposition anleiten (verbal / manuell)"
        ],
        "labelMap": {
          "de": "Beim Transfer von Sitzposition zu Sitzposition anleiten (verbal / manuell)",
          "DEP_EN": "",
          "DEP_FR": ""
        }
      }
    ],
    "size": 10
  }
}

```

# Abbildung einer Interventionssuche im Katalog

## Beispiel aus Apenio
![2018-06-14 18_22_21-apenio teststation](https://user-images.githubusercontent.com/31239752/41425052-e99ae172-6fff-11e8-8c25-94d89a2b2a39.png)

## Zugriff auf den Service

```
http:/{server}:{port}/NksService/rest/v2/search/catalog
```

## Anfrage als Query

```
{
  "order": null,
  "lang": "de",
  "depth": 20,
  "targetSet": [
    {
      "cName": "UrsacheOrdner",
      "structures": [
        "AkutPflege_"
      ],
    }
  ],
  "attributes": [
    {
      "cName": "ÄltereAlter_",
    },
    {
      "cName": "WeiblichGeschlecht_",
    }
  ],
  "combinatedConcept": [
    {
      "cName": "TA11.0",
    }
  ],
  "text": "Verba",
  "mode": 0,
  "deprecated": false
}
```

## Antwort der Anfrage

```
{
  "result": {
    "warnings": [],
    "folders": [
      {
        "type": "entity",
        "superType": "UF40",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA109",
        "label": "Oberflächliche Verletzung mit Beteiligung mehrerer Körperregionen",
        "multiLabel": [
          "Oberflächliche Verletzung mit Beteiligung mehrerer Körperregionen"
        ],
        "labelMap": {
          "de": "Oberflächliche Verletzung mit Beteiligung mehrerer Körperregionen"
        }
      },
      {
        "type": "entity",
        "superType": "UF318",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA1836",
        "label": "Oberflächliche Atmung",
        "multiLabel": [
          "Oberflächliche Atmung"
        ],
        "labelMap": {
          "de": "Oberflächliche Atmung"
        }
      },
      {
        "type": "entity",
        "superType": "UF362",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2080",
        "label": "Wissensdefizit über Gefahren oberflächlicher Atmung",
        "multiLabel": [
          "Wissensdefizit über Gefahren oberflächlicher Atmung"
        ],
        "labelMap": {
          "de": "Wissensdefizit über Gefahren oberflächlicher Atmung"
        }
      },
      {
        "type": "entity",
        "superType": "UF483",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2394",
        "label": "Einfache Wiederherstellung der Oberflächenkontinuität an Haut und Unterhaut durch Naht",
        "multiLabel": [
          "Einfache Wiederherstellung der Oberflächenkontinuität an Haut und Unterhaut durch Naht"
        ],
        "labelMap": {
          "de": "Einfache Wiederherstellung der Oberflächenkontinuität an Haut und Unterhaut durch Naht"
        }
      },
      {
        "type": "entity",
        "superType": "UF39",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA93",
        "label": "Oberflächliche Verletzung des Kopfes oder des Halses",
        "multiLabel": [
          "Oberflächliche Verletzung des Kopfes oder des Halses"
        ],
        "labelMap": {
          "de": "Oberflächliche Verletzung des Kopfes oder des Halses"
        }
      },
      {
        "type": "entity",
        "superType": "UF47",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA173",
        "label": "Oberflächliche Verletzung des Thorax",
        "multiLabel": [
          "Oberflächliche Verletzung des Thorax"
        ],
        "labelMap": {
          "de": "Oberflächliche Verletzung des Thorax"
        }
      },
      {
        "type": "entity",
        "superType": "UF49",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA197",
        "label": "Oberflächliche Verletzung von Schulter, Arm oder Hand",
        "multiLabel": [
          "Oberflächliche Verletzung von Schulter, Arm oder Hand"
        ],
        "labelMap": {
          "de": "Oberflächliche Verletzung von Schulter, Arm oder Hand"
        }
      },
      {
        "type": "entity",
        "superType": "UF48",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA188",
        "label": "Oberflächliche Verletzung des Abdomens, der Lumbosakralgegend und des Beckens",
        "multiLabel": [
          "Oberflächliche Verletzung des Abdomens, der Lumbosakralgegend und des Beckens"
        ],
        "labelMap": {
          "de": "Oberflächliche Verletzung des Abdomens, der Lumbosakralgegend und des Beckens"
        }
      },
      {
        "type": "entity",
        "superType": "UF50",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA207",
        "label": "Oberflächliche Verletzung von Hüfte, Bein oder Fuß",
        "multiLabel": [
          "Oberflächliche Verletzung von Hüfte, Bein oder Fuß"
        ],
        "labelMap": {
          "de": "Oberflächliche Verletzung von Hüfte, Bein oder Fuß"
        }
      },
      {
        "type": "entity",
        "superType": "UF484",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2442",
        "label": "Entfernen oberflächlicher Hautschichten",
        "multiLabel": [
          "Entfernen oberflächlicher Hautschichten"
        ],
        "labelMap": {
          "de": "Entfernen oberflächlicher Hautschichten"
        }
      },
      {
        "type": "entity",
        "superType": "UF55",
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA244",
        "label": "Verbrennungen oder Verätzungen, klassifiziert nach dem Ausmaß der betroffenen Körperoberfläche",
        "multiLabel": [
          "Verbrennungen oder Verätzungen, klassifiziert nach dem Ausmaß der betroffenen Körperoberfläche"
        ],
        "labelMap": {
          "de": "Verbrennungen oder Verätzungen, klassifiziert nach dem Ausmaß der betroffenen Körperoberfläche"
        }
      }
    ],
    "size": 11
  }
}
```