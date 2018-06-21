# Abfrage (Query)

Attribute einer Abfrage (Query):

|Attribute | Beschreibung |
|:------|:--------|
|lang| definiert die Sprache der Anfrage (Wenn ein Suchtext vorhanden ist)|
|returnLang| definiert die Sprache in der Elemente zurückgegeben werden sollen|
|textContext| Name des [Katalogs] (TargetSet) in dem der Suchtext vorkommen soll |
|depth| definiert die maximale Anzahl der Treffer|
|mode| Abhängig von Service kann der Algorithmus spezifiziert werden|
|order| 'tree' oder 'list'|
|deprecated| 'true' wenn auch veraltete Elemente ausgegeben werden sollen|

Elemente einer Abfrage (Query)

|Element| Beschreibung |
|:------|:--------|
|[Template](templates)| Das [Template](templates) gibt vor, in welchem Format das Rückgabe-Objekt ausgegeben werden soll. Es ist ein Objekt mit dem Namen „template“, welches genau die Felder enthält, die (falls vorhanden) in der Rückgabe befüllt werden sollen.|
|[TargetSet](TargetSet)| Ist eine Menge von [Zielen] (TargetSet). Es werden nur Ergebnisse aus dieser Menge der Antwort hinzugefügt.|
|CombinatedConcept| Elemente die in der Abfrage kombiniert werden. Sie haben je nach Service unterschiedliche Bedeutungen. Bei Proposals, Correlation oder Search stellen sie einen Teil des Kontextes dar, in dem sich das System befindet (Zum Beispiel ein Assessment) |
|SearchString| Suchtext oder regulärer Ausdruck|
|[Attributes](attributes)| Terminale [Attribute](attributes) eines Patienten|

