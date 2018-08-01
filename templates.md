![bearbeitung2](https://user-images.githubusercontent.com/31239752/43456443-d1a38eaa-94c3-11e8-82af-d9dbc17247eb.png)

# Templates

Jedes Element im NKS bildet einen Knotenpunkt in einem semantischen Netz. Ausgehend von diesem Knoten können beliebig viele Verbindungen zu Daten oder anderen Elementen bestehen. Damit nur der Teil des Knotens an den Client übertragen wird, der im Kontext der Verwendung des Elements interessiert, kann einer Abfrage ein Template angefügt werden. Dieses spezifiziert, welche Verbindungen übertragen werden sollen.

Wird kein Template übergeben, so greift das System auf ein Default-Template zurück. Dieses ist variabel und kann sich über die Versionen hinweg entwickeln. Daher ist die Verwendung eines spezifischen Templates zu empfehlen. 

Mögliche Elemente, die über ein Template definiert werden können:


* **superType:**
Klasse des Elements oder Oberbegriff (je nach Art und Struktur des Katalogs, aus dem das Element stammt)
* **cat:**
Katalog, aus dem das Ergebnis-Element stammt
* **listIndex:**
Die Liste der Ergebnisse ist nach Relevanz sortiert. Zur leichteren Verarbeitung (z.B. Sortierung) ist der Platz in der Liste als Index genannt.
* **cName:**
Name des Konzept, ID oder Code (je nach Katalog)
* **label:**
Führendes Label des Elements (Spezifiziert nach der angefragten Sprache)
* **evidence:**
Führender Grund der Relevanz des Objekts für diese Anfrage (z.B. Textsuche oder Kontext)
* **score:**
Interner Wert der jeweils führenden Evidence
* **signature:**
Ordnung des Elements im Kontext seines Katalogs (wenn vorhanden)
* **parentSignature:**
Ordnung des Eltern-Elements (wenn vorhanden)
* **multiLabel:**
Alle verfügbaren Labels, die zu diesem Element gefunden wurden
* **labelMap:**
Alle verfügbaren Sprachen, für die ein Label vorhanden ist
* **structures:**
Struktur des Elements, Zieleigenschaften
* **dataRelations:**
Terminale Daten, die das Element enthält (z.B. Pflegeminuten)
* **objectRelations:**
Unmittelbare Relationen des Elements auf andere Elemente des NKS


Beispiele für Templates in Java und C&#35; finden sich auch unter https://github.com/atacamaSoftwareGmbH.

## Code-Beispiel:

Beispiel eines Templates in einer komplexen Abfrage: 

```
{
  "template": {
    "listIndex": 0,
    "superType": "",
    "cat": "",
    "dom": "",
    "cName": "template",
    "uri": "template",
    "label": "",
    "score": "",
    "signature": "",
    "parentSignature": ""
  },
  "mode": 0,
  "depth": 35,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "attributes": [],
  "combinatedConcept": [],
  "text": "beraten"
}
```
