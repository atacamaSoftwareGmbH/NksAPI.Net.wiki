Mit diesem Service kann in Katalogen nach Elementen gesucht werden. Es stehen vier unterschiedliche Modi zu Verfügung über die ein Algorithmus ausgewählt werden kann, der zur Suche verwendet wird. Die Standardsuche (Modus 0) stellt eine abgestufte Verkettung von Ergebnissen unterschiedlicher Algorithmen zusammen. Vorrangig wird die Genauigkeit der Treffer über den Suchtext berücksichtigt, es folgen Treffer die über Synonyme oder semantisch ähnliche Elemente gefunden wurden.

**Adresse des Service:**
```
http://[server]:[port]/NksService/rest/v2/search/catalog
```

**Mögliche Spezifikationen der Algorithmen:**
 
* mode = 0	*DEFAULT* Abgestufte semantische Suche 
* mode = 1	*FIELD* (Nur) Volltextsuche auf alle Label
* mode = 2	*PREFIX* Suche nach genauen Treffern am Anfang des Label
* mode = 3	*INFIX OR* Suchtext or
* mode = 4	*WILDCARD* Leerzeichen werden als Wildcard interpretiert

**Mögliche TargetSet:**


**Beispiele:**

CAT_000_01 Suche im Katalog [Interventionen](interventions) nach Elementen mit dem Suchtext "Varba". Suchmodus ist default.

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

CAT_000_04 Suche im Katalog [Interventionen](interventions) nach Elementen mit dem Suchtext "Mob n pl". Suchmodus ist 4. Es wird nach genauen Treffern gesucht, Anfang, Ende und Leerzeichen werden als Wildcard interpretiert. Erwartetes Ergebnis ist
"IA3020 (Mobilisation nach Plan durchführen)".

```
{
  "mode": 4,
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
  "text": "Mob n pl"
}
```

