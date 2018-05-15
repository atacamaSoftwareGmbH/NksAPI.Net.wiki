Die Spezifikation der Zielmenge (targetSet), aus der Elemente ausgewählt werden sollen, muss mindestens ein Attribut enthalten, den Namen der Zielmenge(cName). Dies könnte die Bezeichnung eines bestimmten Katalogs innerhalb einer Klassifikation sein (z.B. Interventionen), oder auch allgemein der Name einer Klassifikation, in der gesucht werden soll (z.B. ICD-10).

Die Elemente structures innerhalb der targetSet definieren, welcher Struktur das gefragte/gesuchte Element entsprechen muss und welche Eigenschaften es haben soll. Mögliche Struktures können sein:


| Name der Structure | Beschreibung|
| :----------- | :------ |
| AkutPflege_       | Element aus dem Akutpflegebereich   |
| LangzeitPflege_       | Element aus dem Langzeitpflegebereich  |
| PopPflege_       | Element auch in POP vorhanden oder mit POP verknüpft   |
| RehaPflege_      | Element aus dem Rehabereich |
| BehandlungPflege_       | Intervention, die einer Anordnung bedarf   |
| GrundPflege_       | Interventionen, die keiner Anordnung bedarf   |
| AllgemeinPflege_       | allgemeines Element der Pflege   |
| KomplexMaßnahme_       | Element ist Teil eines Komplexmaßnahmen-Protokolls (z.B. FRP)   |
| WoundStructure       | Element hat die Eigenschaft eine Wundsokumentation zu anzustoßen, oder Teil einer Wunddokumentation zu sein (z.B. bestimmte Körperorte)   |

Beispiel: Die gesuchte Ursache soll die Egenschaften Akutpflege und Expertenstandard Sturzprophylaxe haben (**AS_001_04_01**).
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
Sollen sowohl Langzeitpflegemaßnahmen, als auch Akutmaßnahmen erwartet werden (ODER-Verknüpfung), so kann InterventionOrdner zweimal als targetSet eingefügt werden, einmal mit LangzeitPflege_ und einmal mit AkutPflege_ als Struktur-Element. Die TargetSet und ihre Struktur bzw. Eigenschaften können so beliebig durch UND/ODER-Konjunktionen zusammengestellt werden.
