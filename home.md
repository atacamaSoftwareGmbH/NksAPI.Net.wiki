# NKS-Wiki

Dieses Wiki beschreibt: 
  - [die Schnittstellen des NKS](home#schnittstellenbeschreibung-version-2)
  - [Workflows und Module](home#workflow-und-module)
  - [Informationen zum Inhalt](home#informationen-zum-inhalt)


Der apenio® NKS [Nursing Knowledge Server] stellt umfassendes Expertenwissen zentral an einem Ort verfügbar sowie praxisnah und nutzerfreundlich aufbereitet. Das intelligente System entlastet die Pflege bereits bei der Dokumentation wirkungsvoll. Dabei spielt es keine Rolle, welche Fachsprache und welche Pflegeklassifikation verwendet wird.
 
Über die semantische Suche liefert der apenio® NKS plausible und zusammenhängende Ergebnisse. Das System beschleunigt das Finden relevanter (d.h. zum Patienten und zur vorliegenden Situation passender) Maßnahmen, Phänomene, Ursachen & Interventionen. Die so erleichterte Bedienung erlaubt dabei Fehleingaben, unterstützt Synonyme und ist in mehreren Sprachen verfügbar.

apenio® NKS ermöglicht die Kontrolle, Steuerung und Optimierung von Prozessen, Berechnungen und Statistiken - mit allen bekannten Vorteilen für Controlling, Qualitätssicherung, Erlössteigerung, Benchmarking und Interoperabilität. Durch die hinterlegten Regelwerke wird beispielsweise der PKMS automatisch aus der Pflegedokumentation identifiziert und berechnet, ebenso andere Komplexmaßnahmen wie z.B. ATP-Leistungen im geriatrischen Frühreha-Bereich oder HKTL.

apenio® NKS kann reibungslos in bestehende Systeme (z. B. KIS oder PDMS) eingebunden werden. Hersteller von Krankenhausinformationssystemen (KIS) und Dokumentationssoftware für Intensiv-Abteilungen (PDMS) können damit die Leistungsfähigkeit
ihrer Pflegemodule signifikant erhöhen. Die aufeinander aufbauenden Module lassen sich
flexibel zusammenstellen, um die individuellen Anforderungen einer Einrichtung umzusetzen. Dabei wurde besonderer Wert darauf gelegt, dass jede Einrichtung ihre eigenen Pflegestandards komfortabel und übersichtlich abbilden und damit hausspezifische
Verfahrensweisen steuern und Qualität sichern kann.




## Schnittstellenbeschreibung (Version 2)
 - [Migration von V1 auf V2](migration)
 - [REST Services](interface)
   - [Überblick](Overview)
   - [Zugriff (Access)](access)
     - [Zugriff (GET)](get)
     - [Zugriff (POST)](post)
   - [Katalog-Suche (catalog)](search)
   - [Vorschläge (proposal)](proposal)
   - [Expertenvorschläge (link)](link)
   - [Korrelationen (correlation)](correlation)
   - [Inferenzen (inference)](inference)
   - [Kettensuche (chain-search)](chain)
   - [Wartung](trigger)
      - [Statusanzeige](status-trigger)
      - [Neu Laden](reload-trigger)
      - [Debugging](debug-trigger)
   
 - [Kommunikationsojekte](Objects)
   - [Anfrage (Query)](Query)
   - [Antwort (Response)](Response)
   - [Templates](templates)
   - [Default-Template Konfiguration](default-templates)
  
 - [Spezifikationen der Anfrage](Query-Specification)
   - [Suchtiefe (depth)](Depth)
   - [Kombinierte Konzepte](Combinations)
   - [Attribute](attributes)
   - [Suchtext](search-text)
 - [Kataloge, Zielmengen, Strukturen (TargetSet)](TargetSet)
   - [Apenio-Targets](apenio-targets)
   - [Konzepte](combinatedConcepts)
   - [Strukturelemente](structures)
   - [Attribute](attributes)

## Workflow und Module
- [Browsen in Katalogen via Access](Browse%20Catalog)
- [Suche und Zugriff in der Leistungserfassung](Search%20and%20Access)
- [Zugriff auf Expertenstandards](Access%20ES)
- [Vorschläge nach Expertenstandards](Link%20ES)

## Informationen zum Inhalt
- [apenio®](apenio%20&reg;)
  - [Phänomene](Phänomene)
  - [Interventionen](Interventionen)
  - [Körperorte](Körperorte)
  - [Ursachen](Ursachen)
  - [Hilfsmittel](Hilfsmittel)
  - [Standardpflegepläne](Standardpflegepläne)
- [Expertendstandards](expertendstandard%20workflows)
  - [Dekubitusprophylaxe](Dekubitusprophylaxe)
  - [Entlassungsmanagement](Entlassungsmanagement)
  - [Schmerzmanagement bei akuten Schmerzen](Schmerzakut)
  - [Schmerzmanagement bei chronischen Schmerzen](Schmerzchronisch)
  - [Sturzprophylaxe](Sturzprophylaxe)
  - [Förderung der Harnkontinenz](Harnkontinenz)
  - [Chronische Wunden](Chronische%20Wunden)
  - [Ernährungsmanagement](Ernährungsmanagement)
  - [Förderung der physiologischen Geburt](Geburt)
  - [Beziehungsgestaltung bei Demenz](Demenz)
  - [Erhaltung und Förderung der Mobilität](Mobilität)