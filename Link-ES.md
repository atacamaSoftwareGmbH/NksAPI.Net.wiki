![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Vorschläge nach Expertenstandards

## Code-Beispiel

Im Beispiel eines [Zugriffs auf einen Expertenstandard](Access ES) wurde das Element "Einfluss durch Medikamente" UA6314 gefunden. Eine Möglich mit diesem Element weiter zu arbeiten ist, dieses als Kontextinformation zu nutzen und [Interventionen](Interventionen) mit dem Service [Link](link) abzurufen, die zu dieser Ursache UND dem Expertenstandard [Sturzprophylaxe](Sturzprophylaxe) passen:

```
{
  "order": "list",
  "mode": 0,
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ESStu"
      ]
    },
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ESStu"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "InterventionStructure",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    },
    {
      "listIndex": 0,
      "cName": "UA6314",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```
Das Result enthält dann eine Liste mit Vorschlägen für [Interventionen](Interventionen). Möglich wäre zum Bespiel auch ein Zugriff durch die [Kettensuche](chain). Hier könnte der 
Suchtext "Medikament" direkt nach Interventionen ausgewertet werden. Das [Strukturelement](structures) "ESStu" kann in jedem Algorithmus verwendet werden.

```
I5.25.4.3 IA2710 (Ausreichende Möglichkeiten zum Festhalten sicherstellen)
 I1.7.12.5.24 IA494 (Krafttraining durchführen)
 I1.7.12.5.30 IA493 (Koordination trainieren)
 I4.3.25.28 IA1573 (Risiko der Sturzentstehung einschätzen)
 I5.25.4.6 IA2146 (Gefährliche Hindernisse aus dem Weg räumen)
 I5.25.4.16 IA2145 (Nachtlicht anlassen / anmachen)
 I5.25.4.24 IA2142 (Sturzhelm an- / ausziehen)
 I5.25.4.8 IA2141 (Hüftprotektoren an- / ausziehen)
 I2.2.20.10 IA918 (Zu Hüftprotektoren beraten)
 I2.3.11.1.9 IA1055 (Angehörigengespräch zu Möglichkeiten der sozialen und pflegerischen Unterstützung führen)
 I2.2.20.7 IA920 (Zur Auswahl geeigneter Schuhe bei Sturzrisiko beraten)
 I1.2.15.25 IA274 (Hilfsmittel anbieten / einsetzen)
 I2.3.9.7 IA1018 (Interdisziplinäre Fallbesprechung durchführen)
 I5.6.10.7 IA2107 (Umgebung gehbehindertengerecht gestalten)
 I4.3.20.25 IA2620 (Nebenwirkungen von Medikamenten überwachen)
 I5.25.4.11 IA2980 (Rutschsicherheit im Bad sicherstellen)
 I5.25.4.25 IA3390 (Sichern von Bremsen am Nachttisch, Rollstuhl und/oder Bett)
 I5.25.4.4 IA2136 (Bettniveau reduzieren)
 I5.25.4.10 IA2133 (Klingel erklären und erreichbar hinlegen)
 I2.2.12.5.35 IA992 (Zum Sturzrisiko, sowie zu möglichen prophylaktischen Maßnahmen beraten)
 I1.7.12.5.5 IA502 (Aktive Bewegungen trainieren)
```
