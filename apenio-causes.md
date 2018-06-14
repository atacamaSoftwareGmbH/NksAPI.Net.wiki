# Abbildung von einer Ursachensuche mit Textvorschlägen
Mittels des search/proposal Services lässt sich eine Liste von Text und Elementvorschlägen realisieren.

## Beispiel aus Apenio
![2018-06-13 16_01_50-apenio teststation](https://user-images.githubusercontent.com/31239752/41356058-45e73080-6f23-11e8-935e-20bfbd3a8bad.png)

## Abfrage als Query

```
{
  "order": null,
  "lang": "de",
  "depth": 6,
  "targetSet": [
    {
      "type": null,
      "superType": null,
      "listIndex": 0,
      "cat": null,
      "dom": null,
      "cName": "UrsacheOrdner",
      "label": null,
      "lang": null,
      "warnings": null,
      "entryValue": null,
      "evidence": null,
      "score": null,
      "abstracts": null,
      "noxGrade": null,
      "htmlContent": null,
      "structures": [
        "AkutPflege_"
      ],
      "dataRelation": null,
      "objectRelation": null,
      "shapes": null,
      "shapeLabel": null
    }
  ],
  "attributes": null,
  "combinatedConcept": null,
  "text": "Oberfl",
  "template": null,
  "textContext": null,
  "hierarchy": null,
  "mode": 0,
  "deprecated": false
}

```


## Anfrage mittels Query-API in C#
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
        "lang": null,
        "warnings": null,
        "entryValue": null,
        "evidence": null,
        "score": "0.0",
        "abstracts": null,
        "noxGrade": null,
        "htmlContent": null,
        "structures": null,
        "dataRelation": null,
        "objectRelation": null,
        "shapes": null,
        "shapeLabel": null
      },
      {
        "type": "entity",
        "superType": null,
        "listIndex": 2,
        "cat": null,
        "dom": null,
        "cName": "WordProposal",
        "label": "Oberflächenkontinuität",
        "lang": null,
        "warnings": null,
        "entryValue": null,
        "evidence": null,
        "score": "0.0",
        "abstracts": null,
        "noxGrade": null,
        "htmlContent": null,
        "structures": null,
        "dataRelation": null,
        "objectRelation": null,
        "shapes": null,
        "shapeLabel": null
      },
      {
        "type": "entity",
        "superType": null,
        "listIndex": 3,
        "cat": null,
        "dom": null,
        "cName": "WordProposal",
        "label": "oberflächlich",
        "lang": null,
        "warnings": null,
        "entryValue": null,
        "evidence": null,
        "score": "0.0",
        "abstracts": null,
        "noxGrade": null,
        "htmlContent": null,
        "structures": null,
        "dataRelation": null,
        "objectRelation": null,
        "shapes": null,
        "shapeLabel": null
      },
      {
        "type": "entity",
        "superType": "UF40",
        "listIndex": 4,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA109",
        "label": "Oberflächliche Verletzung mit Beteiligung mehrerer Körperregionen",
        "lang": null,
        "warnings": null,
        "entryValue": null,
        "evidence": null,
        "score": "0",
        "abstracts": null,
        "noxGrade": null,
        "htmlContent": null,
        "structures": null,
        "dataRelation": null,
        "objectRelation": null,
        "shapes": null,
        "shapeLabel": null
      },
      {
        "type": "entity",
        "superType": "UF318",
        "listIndex": 5,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA1836",
        "label": "Oberflächliche Atmung",
        "lang": null,
        "warnings": null,
        "entryValue": null,
        "evidence": null,
        "score": "0",
        "abstracts": null,
        "noxGrade": null,
        "htmlContent": null,
        "structures": null,
        "dataRelation": null,
        "objectRelation": null,
        "shapes": null,
        "shapeLabel": null
      },
      {
        "type": "entity",
        "superType": "UF362",
        "listIndex": 6,
        "cat": "UrsacheOrdner",
        "dom": "http://www.apenio.atacama.de/ta#",
        "cName": "UA2080",
        "label": "Wissensdefizit über Gefahren oberflächlicher Atmung",
        "lang": null,
        "warnings": null,
        "entryValue": null,
        "evidence": null,
        "score": "0",
        "abstracts": null,
        "noxGrade": null,
        "htmlContent": null,
        "structures": null,
        "dataRelation": null,
        "objectRelation": null,
        "shapes": null,
        "shapeLabel": null
      }
    ],
    "size": 6
  }
```