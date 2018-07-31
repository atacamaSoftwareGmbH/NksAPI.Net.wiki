# Expertenvorschläge (Link)

Die Funktion der Expertenvorschläge  (*/link*) generiert für eine Menge von [Konzepten](combinatedConcepts) aus bisher bekannten Teilen des Pflegeprozesses Elemente, die zu diesem Patienten passen. Bildet ein Set aus Konzepten einen Patientenzustand ab, so können zum Bespiel fachgerechte [Interventionen](Interventionen) abgerufen werden. Der Service eignet sich jedoch auch als Filter, um für einen bestimmten [Körperteil](Körperorte) relevante Krankheiten oder [Phänomene](Phänomene) abzurufen, oder Rückwärts nach passenden Diagnosen zu suchen, falls bereits eine Pflegeplanung erfolgt ist.

## Service-URL:

```
http://[server]:[port]/NksService/rest/v2/search/link
```

## Service-Spezifikationen:

Der Algorithmus kann über den Modus auf zwei verschiedene Arten angesprochen werden. Im einfachen Fall kann im Modus 0 unabhängig von der Art der Kombination eingebrachter Konzepten (Ursachen, Ausprägungen, Körperorte usw.) die Rückgabe wenigstens für ein Element dieser Menge relevanter Vorschläge abgerufen werden. Im strikteren Modus 1 werden passende Element-Tupel zum Beispiel aus Ausprägung, Ursache und Körperort oder Intervention, Ursache Körperort zusammengefasst, zu denen Vorschläge errechnet werden:

|Modus|Logik|Beschreibung|
|:----|:----|:-----------|
|0    | OR   |	Vereinigung aller passenden Elemente |
|1    | AND  |	Schnittmenge passender Element-Tupel |

Es ist zu empfehlen die Element-Kombinationen bereits im Anfrageobjekt zusammen zu stellen und ggf. einzelne Abfragen im Modus 1 durchzuführen. Sinnvoll kann jeweils eine Abfrage je pflegerischem Phänomen oder Diagnose sein. 

![linkS1](https://user-images.githubusercontent.com/31239752/40720519-4f56c3e0-6417-11e8-84d5-9c50bd546ff2.png)




## Code-Beispiele:

Das Element *"PC1401, Atemgeräusch: Leichter exspiratorischer Stridor"* und *"UA1101, Chronisch obstruktive Lungenkrankheiten (COPD)"* sind in dieser Abfrage als Kontextinforamtion angefügt. Abgefragt werden Interventionen, die zu diesen Elementen passen. 

```
{
  "mode": 0,
  "depth": 0,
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
      "cName": "UA1101",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "PC1401",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
Bei Modus 0 werden 158 Interventionen vorgeschlagen, die entweder zur Ursache oder zur Ausprägung passen. Der Modus 1 liefert 29 Ergebnisse, die genau auf die Kombination zutreffen.

Vorschläge für Interventionen bei einer angefügten Diagnose:

```
{
  "mode": 0,
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "InterventionBundleOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "I64",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
