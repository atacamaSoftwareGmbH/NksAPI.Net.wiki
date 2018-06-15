# Abbildung von einer Ursachensuche mit Textvorschlägen
Mittels des search/proposal Services lässt sich eine Liste von Text und Elementvorschlägen realisieren.

## Beispiel aus apenio<sup>&reg;</sup>
![2018-06-13 16_01_50-apenio teststation](https://user-images.githubusercontent.com/31239752/41356058-45e73080-6f23-11e8-935e-20bfbd3a8bad.png)

## Abfrage als Query

```
{
  "order": null,
  "lang": "de",
  "depth": 6,
  "targetSet": [
    {
      "cName": "UrsacheOrdner",
      "structures": [
        "AkutPflege_"
      ],
    }
  ],
  "text": "Oberfl",
  "mode": 0,
  "deprecated": false
}

```


## Anfrage mittels Query-API in C&#35;
```
SimpleQueryBuilder builder = Nks.NewConnection().PrepareRequest().Search().Proposal()
                .CreateSimpleQuery()
                .AddTargets()
                    .Causes().AddStructure("AkutPflege_").Done()
                .Done()
                .SetSearchText("Oberfl")
                .SetDepth(6);
NksResponse response = await builder.Execute();
```

## Antwort

```
{
  "result": {
    "warnings": [],
    "folders": [
      {
        "type": "entity",
        "superType": null,
        "listIndex": 1,
        "cat": null,
        "dom": null,
        "cName": "WordProposal",
        "label": "Flächendesinfektion",
      },
      {
        "type": "entity",
        "superType": null,
        "listIndex": 2,
        "cat": null,
        "dom": null,
        "cName": "WordProposal",
        "label": "Oberflächenkontinuität",
      },
      {
        "type": "entity",
        "superType": null,
        "listIndex": 3,
        "cat": null,
        "dom": null,
        "cName": "WordProposal",
        "label": "oberflächlich",
      },
      {
        "type": "entity",
        "superType": "UF40",
        "listIndex": 4,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA109",
        "label": "Oberflächliche Verletzung mit Beteiligung mehrerer Körperregionen",
      },
      {
        "type": "entity",
        "superType": "UF318",
        "listIndex": 5,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA1836",
        "label": "Oberflächliche Atmung",
      },
      {
        "type": "entity",
        "superType": "UF362",
        "listIndex": 6,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2080",
        "label": "Wissensdefizit über Gefahren oberflächlicher Atmung",
      }
    ],
    "size": 6
  }
```

#Abbildung einer Ursachensuche im Katalog

## Beispiel aus apenio<sup>&reg;</sup>

![2018-06-14 11_26_15-apenio teststation](https://user-images.githubusercontent.com/31239752/41405577-56ad9c68-6fca-11e8-960b-80b429d6cdd8.png)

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
  "text": "Oberfl",
  "mode": 0,
  "deprecated": false
}
```

## Anfrage mittels Query-API in C&#35;

```
SimpleQueryBuilder builder = Nks.NewConnection(Server).PrepareRequest().Search().Catalog()
                .CreateSimpleQuery()
                .AddTargets()
                    .Causes().AddStructure("AkutPflege_").Done()
                .Done()
                .AddAttributes()
                    .Aged()
                    .Female()
                .Done()
                .AddConcept("TA11.0").Done()
                .SetSearchText("Oberfl")
                .SetDepth(20);
            NksResponse response = await builder.Execute();
```

## Antwort des Queries

```
{
  "result": {
    "warnings": [],
    "folders": [
      {
        "type": "entity",
        "superType": "UF40",
        "listIndex": 1,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA109",
        "label": "Oberflächliche Verletzung mit Beteiligung mehrerer Körperregionen",
      },
      {
        "type": "entity",
        "superType": "UF318",
        "listIndex": 2,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA1836",
        "label": "Oberflächliche Atmung",
      },
      {
        "type": "entity",
        "superType": "UF362",
        "listIndex": 3,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2080",
        "label": "Wissensdefizit über Gefahren oberflächlicher Atmung",
      },
      {
        "type": "entity",
        "superType": "UF483",
        "listIndex": 4,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2394",
        "label": "Einfache Wiederherstellung der Oberflächenkontinuität an Haut und Unterhaut durch Naht",
      },
      {
        "type": "entity",
        "superType": "UF39",
        "listIndex": 5,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA93",
        "label": "Oberflächliche Verletzung des Kopfes oder des Halses",
      },
      {
        "type": "entity",
        "superType": "UF47",
        "listIndex": 6,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA173",
        "label": "Oberflächliche Verletzung des Thorax",
      },
      {
        "type": "entity",
        "superType": "UF49",
        "listIndex": 7,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA197",
        "label": "Oberflächliche Verletzung von Schulter, Arm oder Hand",
      },
      {
        "type": "entity",
        "superType": "UF48",
        "listIndex": 8,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA188",
        "label": "Oberflächliche Verletzung des Abdomens, der Lumbosakralgegend und des Beckens",
      },
      {
        "type": "entity",
        "superType": "UF50",
        "listIndex": 9,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA207",
        "label": "Oberflächliche Verletzung von Hüfte, Bein oder Fuß",
      },
      {
        "type": "entity",
        "superType": "UF484",
        "listIndex": 10,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2442",
        "label": "Entfernen oberflächlicher Hautschichten",
      },
      {
        "type": "entity",
        "superType": "UF55",
        "listIndex": 11,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA244",
        "label": "Verbrennungen oder Verätzungen, klassifiziert nach dem Ausmaß der betroffenen Körperoberfläche",
      },
      {
        "type": "entity",
        "superType": "UF1028",
        "listIndex": 12,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA4326",
        "label": "Revision, Wechsel und Entfernung einer Endoprothese an Gelenken der oberen Extremität",
      },
      {
        "type": "entity",
        "superType": "UF186",
        "listIndex": 13,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA1122",
        "label": "Sonstige Krankheiten der oberen Atemwege",
      },
      {
        "type": "entity",
        "superType": "UF298",
        "listIndex": 14,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA6019",
        "label": "Eingeschränkte Bewegungsfähigkeit einer oberen Extremität",
      },
      {
        "type": "entity",
        "superType": "UF38",
        "listIndex": 15,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA46",
        "label": "Monoplegie einer oberen Extremität",
      },
      {
        "type": "entity",
        "superType": "UF134",
        "listIndex": 16,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA5810",
        "label": "Angeborene Fehlbildungen des oberen Verdauungstraktes",
      },
      {
        "type": "entity",
        "superType": "UF41",
        "listIndex": 17,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA120",
        "label": "Verletzung der oberen Extremität, Höhe nicht näher bezeichnet",
      },
      {
        "type": "entity",
        "superType": "UF38",
        "listIndex": 18,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA44",
        "label": "Diparese und Diplegie der oberen Extremitäten",
      },
      {
        "type": "entity",
        "superType": "UF34",
        "listIndex": 19,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA91",
        "label": "Mononeuropathien der oberen Extremität",
      },
      {
        "type": "entity",
        "superType": "UF180",
        "listIndex": 20,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA1088",
        "label": "Akute Infektionen an mehreren oder nicht näher bezeichneten Lokalisationen der oberen Atemwege",
      },
      {
        "type": "entity",
        "superType": "UF1028",
        "listIndex": 21,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA4325",
        "label": "Implantation einer Endoprothese an Gelenken der oberen Extremität",
      },
      {
        "type": "entity",
        "superType": "UF41",
        "listIndex": 22,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA119",
        "label": "Fraktur der oberen Extremität, Höhe nicht näher bezeichnet",
      },
      {
        "type": "entity",
        "superType": "UF1068",
        "listIndex": 23,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA4465",
        "label": "Diagnostische Endoskopie der oberen Verdauungstraktes",
      },
      {
        "type": "entity",
        "superType": "UF1026",
        "listIndex": 24,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA4280",
        "label": "Offen chirurgische Refixation und Plastik am Kapselbandapparat des oberen Sprunggelenks",
      },
      {
        "type": "entity",
        "superType": "UF298",
        "listIndex": 25,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA6018",
        "label": "Eingeschränkte Bewegungsfähigkeit beider oberen Extremitäten",
      },
      {
        "type": "entity",
        "superType": "UF137",
        "listIndex": 26,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA787",
        "label": "Reduktionsdefekte der oberen Extremität",
      },
      {
        "type": "entity",
        "superType": "UF382",
        "listIndex": 27,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2159",
        "label": "Offenhalten der oberen Atemwege durch Maske oder Intubation",
      }
    ],
    "size": 27
  }
}
```