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
|[Template](templates)| Das [Template](templates) gibt vor, in welchem Format das Rückgabe-Objekt ausgegeben werden soll. Es ist ein Objekt mit dem Namen „template“, welches genau die Felder enthält, die (falls vorhanden) in der Rückgabe befüllt werden sollen.|
|[TargetSet](TargetSet)| Ist eine Menge von [Zielen] (TargetSet). Es werden nur Ergebnisse aus dieser Menge der Antwort hinzugefügt.|
|CombinatedConcept| Elemente die in der Abfrage kombiniert werden. Sie haben je nach Service unterschiedliche Bedeutungen. Bei Proposals, Correlation oder Search stellen sie einen Teil des Kontextes dar, in dem sich das System befindet (Zum Beispiel ein Assessment) |
|SearchString| Suchtext oder regulärer Ausdruck|
|[Attributes](attributes)| Terminale [Attribute](attributes) eines Patienten|

