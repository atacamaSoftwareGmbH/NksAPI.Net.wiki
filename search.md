Mit diesem Service kann in Katalogen nach Elementen gesucht werden. Es stehen vier unterschiedliche Modi zu Verfügung über die ein Algorithmus ausgewählt werden kann, der zur Suche verwendet wird. Die Standardsuche (Modus 0) stellt eine abgestufte Verkettung von Ergebnissen unterschiedlicher Algorithmen zusammen. Vorrangig wird die Genauigkeit der Treffer über den Suchtext berücksichtigt, es folgen Treffer die über Synonyme oder semantisch ähnliche Elemente gefunden wurden.

**Adresse des Service:**
```
http://[server]:[port]/NksService/rest/v2/search/catalog
```

**Mögliche Spezifikationen der Algorithmen:**
 
* mode = 0	*DEFAULT* Abgestufte semantische Suche 
* mode = 1	*FIELD* (Nur) Volltextsuche auf alle Label
* mode = 2	*PREFIX* Suche nach genauen Treffern am Anfang des Label
* mode = 3	*REGEX* Suchtext wird als regulärer Ausdruck ausgewertet (Match) 

**Mögliche TargetSet:**


**Beispiele:**

CAT_000_01 Suche im Katalog [Interventionen](interventions) 

```
{
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 100,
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
  "combinatedConcept": [],
  "text": "Verba"
}
```




Suche nach "ätherischen einreiben" im Interventionen-Ordner, Testfalls **LE_002_04_00**:

```
{
  "textContext": "thing",
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 30,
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
  "combinatedConcept": [],
  "text": "ätherischen einreiben"
}
```