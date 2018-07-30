# Katalog-Suche

Mit diesem Service kann in Katalogen nach Elementen gesucht werden. Es stehen vier unterschiedliche Modi zu Verfügung über die ein Algorithmus ausgewählt werden kann, der zur Suche verwendet wird. Die Standardsuche (Modus 0) stellt eine abgestufte Verkettung von Ergebnissen unterschiedlicher Algorithmen zusammen. Vorrangig wird die Genauigkeit der Treffer über den Suchtext berücksichtigt, es folgen Treffer die über Synonyme oder semantisch ähnliche Elemente gefunden wurden.

## Use-Cases (Beispiele)

>  Suche nach [pflegerischen Interventionen](Interventionen) mit dem Text 'Varba'.
>  Suche nach [Körperorten](bodylocations) mit dem Text 'Eierstock', obschon der Patient männlichen Geschlechts ist.
>  Anzeige von [pflegerischen Interventionen](Interventionen), in dessen Label genau die Buchstaben 'Mob n pl' vorkommen.

## Adresse des Service:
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

CAT_000_00_00 Suche im Katalog [Interventionen](interventions) nach Elementen mit dem Suchtext "Varba". Suchmodus ist default.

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

CAT_000_00_04 Suche im Katalog [Interventionen](interventions) nach Elementen mit dem Suchtext "Mob n pl". Suchmodus ist 4. Es wird nach genauen Treffern gesucht, Anfang, Ende und Leerzeichen werden als Wildcard interpretiert. Erwartetes Ergebnis ist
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

CAT_000_04_01 Suche im Katalog [Körperorte](bodylocations) nach dem Begriff "Eierstock". Das Attribute MännlichGeschlecht_ führt dazu, dass die Ergebnisliste leer ist. Wird das
Attribut entfernt oder durch WeiblichGeschlecht_ ersetzt, so wird ein Ergebnis zurückgegeben. Mehr zum Einsatz von Attributen ist im Artikel [Attribute](attributes) zu finden.

```
{
  "mode": 0,
  "depth": 30,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "KoerperOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [
    {
      "listIndex": 0,
      "cName": "MännlichGeschlecht_",
      "score": "0.0",
      "apenioStorno": false
    }
  ],
  "combinatedConcept": [],
  "text": "Eierstock"
}
```

