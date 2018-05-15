http://[server]:[port]/NksService/rest/v2/search/catalog


**Spezifikationen der Suche über das Element *mode*:**
        * mode = 0	*DEFAULT* Abgestufte semantische Suche 
	* mode = 1	*FIELD* Volltextsuche auf das Feld Multilabel
	* mode = 2	*PREFIX* Suche nach Treffern am Anfang des Label
	* mode = 3	*REGEX* Ermöglicht reguläre Ausdrücke (Match) 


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