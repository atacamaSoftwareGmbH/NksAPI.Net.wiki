# Überblick Rest Services


| -------- | -------- | -------- |
| Name | Beschreibung |

![nks_care_modules](https://user-images.githubusercontent.com/31239752/43384684-06205504-93df-11e8-83c4-e72e444796bf.PNG)

> Mit dem apenio NKS ist umfassendes [Expertenwissen](apenio%20&reg;) zentral über eine moderne Schnittstelle verfügbar sowie praxisnah und nutzerfreundlich aufbereitet. Das intelligente System entlastet die Pflege bereits bei der Dokumentation wirkungsvoll. Dabei spielt es keine Rolle, welche Fachsprache und welche Pflegeklassifikation verwendet wird. Je nach Anforderung kann für die Dokumentation und Planung eine geeignete Klassifikation genutzt werden.  

Abfragen an den NKS sind für einfache Zugriffe auf Elemente, Daten oder Strukturen über [GET](get) möglich. Äquivalente Abfragen, die mit Kontextinformationen (z.B. Patientenmerkmalen) spezifiziert werden, sowie komplexe und logische Abfragen werden in einem [Abfrageobjek (Query)](Query) formuliert und an die entsprechende Adresse via [POST](POST) abgesetzt.

## Basisfunktionen des NKS:


| Name | Beschreibung | Beispiel |
| -------- | -------- | -------- |
| [Zugriff (Access)](access) | Zugriff auf Elemente oder Gruppen von Elementen   | *Element mit der ID IA123*, *Elemente mit der Eigenschaft Langzeit-Pflege*, *Katalog der pflegerischen Interventionen 'Kommunizieren'* |
| [Katalog (catalog)](search) | Suche in bestimmten Katalogen   | *Phänomene mit dem Wort 'Mobilität'*|
| [Vorschläge (proposal)](proposal) | Schlägt Elemente vor, die zu einem Kontext oder einer Phrase passen| *Elemente zum Thema 'Demenz_'*, *Elemente zur Phrase 'endoskopisch'*|
| [Expertenvorschläge (link)](link) | Zugriff auf durch Expertenwissen fundierte Verbindungen.   | *Interventionen zu eingeschränkter Mobilität auf Grund eines operativen Eingriffs*, *Ursachen für eingeschränkte Mobilität* |
| [Korrelationen (correlation)](correlation) | Zeigt Querverbindungen von Elementen zu einem Kontext auf| *Elemtente, die bei 'Herausfordernden Verhalten', 'Hochaltrigkeit' und 'Fehlender Orientierung' auch vorkommen* |
| [Kettensuche (chain-search)](chain) | Verbindung verschiedener Basisfunktionen, um Workflows zu optimieren | *Zeige Querverbindungen zu Ursachen, die Phänomene auslösen, auf die Interventionen passen, in denen  'Verband wechseln' vorkommt*|

 
## Atomare Funktionen:  

| Name | Beschreibung |
| -------- | -------- |
| [Inferenzen (inference)](inference) | cell 2   |


## Funktionen zur Wartung des Systems:

| Name | Beschreibung |
| -------- | -------- |
| [Status](status-trigger)   | Zeigt die Status-Informationen des Systems auf einer HTML-Seite an. |
| [Neu Laden](reload-trigger)   | Zwingt das System zu einem erneuten Laden aller Inhalte.   |
| [Debugging](debug-trigger)  | Ermöglicht die Steuerung des Logging und die Anzeige der letzten Meldungen |

## Übersicht der Service-Struktur:

![Service-Struktur](/uploads/7ec9f8c8071bb5e9b6a10b440741fd2d/Service-Struktur.PNG)

