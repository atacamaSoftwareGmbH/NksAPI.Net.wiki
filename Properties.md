# Properties

Über die Einstellungen des NKS können einige Konstanten Instanz-Spezifisch definiert werden.
Die Datei *nks.properties* befinden sich im main-Verzeichnis des NKS

```
...\[SERVER_HOME]\modules\de\atacama\apenio\nks\main

```

** 1. Einstellungen Global ** 

Die globalen Einstellungen betreffen den Modus des Servers. Dieser muss auf 
apenio eingestellt sein. Alternative Modi werden nur in der Entwicklung und im Test benötigt.

global.mode = apenio

Die appmodes entsprechen den möglichen Applikationsmodi in apenio®. Sie entscheiden, welche Strukturelemente Entitäten aufweisen müssen, um in Suchergebnissen aufzutauchen. (all und null müssen obligatorisch enthalten sein). Diese Einstellung greift dann, wenn der Client keinen einzigen Modus in der Abfrage vorgibt (bis 1.7.). Diese Einstellung wird mit der Version 1.8. (KIS-Rdy) entfernt.

global.appmodes = ak;all;null


** 2. NB (NaiveBayes)  **

Hier kann eingestellt werden, ob NKS seinen Models aus den Kundendaten erzeugen soll
(maschinelles Lernen). Wird diese Einstellung auf true gestellt, muss eine valide Datenbankverbindung bestehen (s. JdbcConfig.xml). Bei false müssen die in nb.model.list spezifizierten Modelle als Dateien im Content-Ordner vorliegen.

ACHTUNG: Ein Nebeneffekt ist, dass beim aktivierten Lernen und leerer Datenbank (keine erbrachten Leistungen) keine Interventionen für AddHoc-Leistungen in der Leistungserfassung und für den Maßnahmenplan vorgeschlagen werden können. Deshalb wird empfohlen, dass im PE Bereich der Lernen zunächst auf false gestellt wird, bis die Datenbank zu einem gewissen Grad mit Leistungen gefüllt ist.

nb.learning = false

Die Liste enthält die Dateinamen inkl. Backslash und wird mit ; separiert:

nb.model.list = /AdHocIntervention.pm; /ApenioLinks.pm; /VeryLargeAssessmentModel.pm

Nicht jede Station muss/soll für das maschinelle Lernen Berücksichtigung finden. Daher ist es notwendig alle Stationen, auf denen gelernt werden soll, semikolon-separiert anzugeben:

nb.model.locations = 31;32;33;34;35

Ist das maschinelle Lernen aktiviert (nb.learning=true), so muss das Intervall definiert werden. Dieses gibt an, wie regelmäßig und an welchen Zeitpunkten die Routine ausgeführt werden soll. Der Startzeitpunkt gibt den Zeitpunkt an, an dem das allererste Mal die Routine durchgeführt wird, das Intervall in Sekunden, wie oft dieser Vorgang durchgeführt werden soll. Soll an einem Tag jeweils zum gleichen Zeitpunkt gestartet werden, z.B. jede Woche oder alle 2 Tage, so ist der Wert jeweils ein Vielfaches von 86400.

scheduling.learning.start = 04:00
scheduling.learning.intervall = 86400


**3. Ontology**

Wird eine OWL2 Ontologie verwendet, wird hier die Datei, der Namespace und das Wurzelelement der
Ontologie angegeben. Die folgen Werte sind bis auf weiteres obligatorisch:

ontology.ressource = /sdbaseRaw.owl
ontology.prefix = sdbase;
ontology.root = ArtikelNachTaxonomie

**4. Search (Elastic-Search)**

Der Name des Search-Clusters muss in einem Netzwerkumfeld eindeutig sein (Das ist von Bedeutung, wenn weitere Instanzen von ElasticSearch oder Lucene auf dem Netzwerk laufen. Der Namespace apenio sollte grundsätzlich unkritisch sein):

search.cluster = apeniocluster12



content.properties