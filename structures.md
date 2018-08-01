# Strukturelemente (structures)

Die Spezifikation einer Entität der [Kataloge, Zielmengen, Strukturen (TargetSet)](TargetSet), die aus der Zielmenge ausgewählt werden soll, kann über Attribute und Strukturen erfolgen.

Die Elemente *structures* innerhalb eines targetSet definieren, welcher Struktur das gefragte/gesuchte Element entsprechen muss, welche Eigenschaften es haben soll. Sie können jedem [targetSet](Targetset) zugefügt werden, unabhängig davon, welcher Service aufgerufen wird. Die Auswertung der Eigenschaften geschieht den Algorithmen nachgelagert und funktioniert daher ähnlich einem Filter, der über die Ergebnismenge gelegt wird.

![structure_view](https://gitlab01.corp.atacama.de/nks/NksMain/uploads/2c8791fb74877c66eca537b3eb2277d2/structure_view.PNG)

## Beispielhafte Aufzählung von Structures

| Name der Structure | Beschreibung|
| :----------- | :------ |
| AkutPflege_       | Element aus dem Akutpflegebereich   |
| LangzeitPflege_       | Element aus dem Langzeitpflegebereich  |
| ...      | ...   |
| KomplexMaßnahme_       | Element ist Teil eines Komplexmaßnahmen-Protokolls (z.B. FRP)   |
| WoundStructure       | Element hat die Eigenschaft eine Wundsokumentation zu anzustoßen, oder Teil einer Wunddokumentation zu sein (z.B. bestimmte Körperorte)   |

## Code-Beispiel

Die gesuchte Ursache soll die Egenschaften "Akutpflege" und "Expertenstandard Sturzprophylaxe" haben (**AS_001_04_01**).
```
{
  "mode": 0,
  "lang": "de",
  "returnLang": "de",
  "depth": 0,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "UrsacheOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": [
        "ESStu",
        "AkutPflege_"
      ]
    }
  ],
  "attributes": [],
  "combinatedConcept": [],
  "text": "Angst"
}
```


**Hinweis zur Verwendung als UND/ODER:**
Sollen sowohl Langzeitpflegemaßnahmen als auch Akutmaßnahmen erwartet werden (ODER-Verknüpfung), so kann InterventionOrdner zweimal als targetSet eingefügt werden, einmal mit LangzeitPflege_ und einmal mit AkutPflege_ als Struktur-Element. Die TargetSets und ihre Struktur bzw. Eigenschaften können so beliebig durch UND/ODER-Konjunktionen zusammengestellt werden.

### Spezifische Strukturen
BehandlungPflege_
 
 * AllgemeinPflege_
 * UnbestimmtPflege_
**Arten von pflegerischen Interventionen:**
| Name der Structure | Beschreibung|
| :----------- | :------ |:------ | 
| GrundPflege_| Pflege eines Menschen bezüglich seiner grundsätzlichen Bedürfnisse (z.B. Körperpflege)|
| AllgemeinPflege_| Pflege ohne spezifischen Themenbezug|
| BehandlungPflege_| Pflege die in besonderem therapeutischen Zusammenhang steht|
| UnbestimmtPflege_| Pflege die nicht spezifiziert wurde|

**SIS-Strukturen aus der Langzeitpflege:**

| Name der Structure | Beschreibung|
| :----------- | :------ |
| SIS1KognitionKommunikation_| Themenbereich Kognition und Kommunikation|
| SIS2MobilitaetBeweglichkeit_|  Themenbereich Mobilität und Beweglichkeit |
|SIS3Krankheitsbezug_ | Themenbereich Krankheiten und Medikamente|
| SIS4Selbstversorgung_|  Themenbereich Selbstversorgung |
| SIS5Soziales_| Themenbereich Soziales|
| SIS6Wohnen_| Themenbereich Wohnen|
