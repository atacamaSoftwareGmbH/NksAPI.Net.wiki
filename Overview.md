# Überblick Rest Services



>  Mit dem apenio NKS ist umfassendes [Expertenwissen](apenio%20&reg;) zentral über eine moderne Schnittstelle verfügbar sowie praxisnah und nutzerfreundlich aufbereitet. Das intelligente System entlastet die Pflege bereits bei der Dokumentation wirkungsvoll. Dabei spielt es keine Rolle, welche Fachsprache und welche Pflegeklassifikation verwendet wird. Je nach Anforderung kann für die Dokumentation und Planung eine geeignete Klassifikation genutzt werden.
 

## Basisfunktionen des NKS:

Abfragen an die Module des NKS sind für einfache [Zugriffe](access) auf Elemente, Daten oder Strukturen über [GET](get) möglich. Alle anderen Abfragen, die auch mit zusätzlichen Informationen (z.B. [Patientenmerkmalen](attributes)) spezifiziert werden können, sowie komplexe und logische Abfragen an das semantische Netz, werden in einem einheitlichen [Abfrageobjek (Query)](Query) formuliert und an die entsprechende Adresse via [POST](POST) abgesetzt.

Die folgenden Tabellen geben einen Überblick über die Services, die der NKS bereithält, um an jeder Stelle des Pflegeprozesses genau die Informationen zu erhalten, die den weiteren Workflow optimal unterstützt:

| Name | Beschreibung | Beispiel |
| -------- | -------- | -------- |
| [Zugriff (Access)](access) | Zugriff auf Elemente oder Gruppen von Elementen   | *Zugriff auf ein Element mit dem Code IA123*,<br/> *Zugriff auf Elemente mit der Eigenschaft 'Langzeit-Pflege'*,<br/> *Zugriff auf Katalog der pflegerischen Interventionen im Bereich 'Kommunizieren'* |
| [Katalog (catalog)](search) | Suche in bestimmten Katalogen   | *Suche von Phänomenen mit dem Wort 'Mobilität'*|
| [Vorschläge (proposal)](proposal) | Vorschlag von Elementen, die zu einem Kontext oder einer Phrase passen| *Vorschlag von Elementen zum Thema 'Demenz' oder zur Phrase 'digital ausräumen'*|
| [Expertenvorschläge (link)](link) | Zugriff auf durch Expertenwissen fundierte Verbindungen.   | *Anzeige von  Interventionen zu eingeschränkter Mobilität*,<br/> *Anzeige von Ursachen für eingeschränkte Mobilität* |
| [Korrelationen (correlation)](correlation) | Anzeige von Querverbindungen von Elementen zu einem Kontext auf| *Anzeige von Elemtenten, die bei 'Herausforderndes Verhalten', 'Hochaltrigkeit' und 'Fehlender Orientierung' auch vorkommen* |
| [Kettensuche (chain-search)](chain) | Verbindung verschiedener Basisfunktionen, um Workflows zu optimieren | *Anzeige von Querverbindungen zu Ursachen, die Phänomene auslösen, auf die Interventionen passen, in denen 'Verband wechseln' vorkommt*|

 
## Atomare Funktionen:  

| Name | Beschreibung |
| -------- | -------- |
| [Inferenzen (inference)](inference) | Zugriff auf atomare Inferenzen des Systems. |


## Funktionen zur Wartung des Systems:

| Name | Beschreibung |
| -------- | -------- |
| [Status](status-trigger)   | Zeigt die Status-Informationen des Systems auf einer HTML-Seite an. |
| [Neu Laden](reload-trigger)   | Zwingt das System zu einem erneuten Laden aller Inhalte.   |
| [Debugging](debug-trigger)  | Ermöglicht die Steuerung des Logging und die Anzeige der letzten Meldungen |

## Übersicht der Service-Struktur:

![service-struktur](https://user-images.githubusercontent.com/31239752/43521827-aceb97f4-9597-11e8-914b-94d2e3ac80e9.PNG)

