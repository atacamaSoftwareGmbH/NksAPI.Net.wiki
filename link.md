Durch Aufruf des Service /link können für eine Menge [Konzepte](combinatedConcepts) Vorschläge für Elemente abgerufen werden, die zum Beispiel Teil des Pflegegeprozesses sind. Bildet ein Set aus Konzepten einen Patientenzustand ab, so können fachgerechte Interventionen abgerufen werden. Der Service eignet sich jedoch auch als Filter, um für einen bestimmten Körperbereich relevante Krankheiten oder Phänomene abzurufen.

**Adresse des Service:**

```
http://[server]:[port]/NksService/rest/v2/search/link

```
**Mögliche Spezifikationen:**

Der Algorithmus kann über den Modus auf zwei verschiedene Arten angesprochen werden. Im einfachen Fall kann im Modus 0 unabhängig von der Art der Kombination eingebrachter Konzepten (Ursachen, Ausprägungen, Körperorte usw.) die Rückgabe wenigstens für ein Element dieser Menge relevanter Vorschläge abgerufen werden. Im strikteren Modus 1 werden passende Element-Tupel zum Beispiel aus Ausprägung, Ursache und Körperort oder Intervention, Ursache Körperort zusammengefasst, zu denen Vorschläge errechnet werden:

|Modus|Logik|Beschreibung|
|:----|:----|:-----------|
|0    | OR   |	Vereinigung aller passenden Elemente |
|1    | AND  |	Schnittmenge passender Element-Tupel |

Es ist zu empfehlen die Element-Kombinationen bereits im Anfrageobjekt zusammen zu stellen und ggf. einzelne Abfragen im Modus 1 durchzuführen. Sinnvoll kann jeweils eine Abfrage je pflegerischem Phänomen oder Diagnose sein. 

![linkS1](/uploads/cdfbeafbb2e922d20b59de9d2267e4f8/linkS1.PNG)

**Beispiele:**



Folgende Abfrage **LE_003_02** fragt nach Vorschlägen für Interventionen bei einer
vorhandenen ICD-10:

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
