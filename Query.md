![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Anfrage (Query)

## Attribute einer Anfrage (Query):

|Attribute | Beschreibung |
|:------|:--------|
|lang| definiert die Sprache der Anfrage (Wenn ein Suchtext vorhanden ist)|
|returnLang| definiert die Sprache in der Elemente zurückgegeben werden sollen|
|textContext| liefert den Namen des [Katalogs] (TargetSet), in dem der Suchtext vorkommen soll |
|depth| definiert die maximale Anzahl der Treffer|
|mode| spezifiziert den Algorithmus abhängig vom Service|
|order| ordnet die Ergebnisse als 'tree' oder 'list'|
|deprecated| definiert über 'true', dass auch veraltete Elemente ausgegeben werden sollen|

## Elemente einer Anfrage (Query)

|Element| Beschreibung |
|:------|:--------|
|[Template](templates)| gibt vor, in welchem Format das Rückgabe-Objekt ausgegeben werden soll. Es ist ein Objekt mit dem Namen „template“, welches genau die Felder enthält, die (falls vorhanden) in der Rückgabe befüllt werden sollen.|
|[TargetSet](TargetSet)| stellt eine Menge von [Zielen] (TargetSet) dar. Es werden nur Ergebnisse aus dieser Menge der Antwort hinzugefügt.|
|CombinatedConcept| liefert Elemente, die in der Abfrage kombiniert werden. Sie haben je nach Service unterschiedliche Bedeutungen. Bei [Proposals](Proposal), [Correlation](Correlation) oder [Search](Search) stellen sie einen Teil des Kontextes dar, in dem sich das System befindet (zum Beispiel ein Assessment). |
|SearchString| ist der Suchtext oder ein regulärer Ausdruck|
|[Attributes](attributes)| sind die terminalen [Attribute](attributes) eines Patienten|

