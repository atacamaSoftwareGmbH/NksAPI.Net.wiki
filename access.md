Access stellt alle Informationen einzelner Elemente oder strukturierter Mengen von Elementen bereit. Dieser Service ermöglicht zum Einen das [Browsen](Browse%20Catalog) durch die einzelnen Kataloge, zum anderen den schnellen Zugriff auf einzelne Elemente. 

### Use-Cases (Beispiele)

>  Zugriff auf alle Informationen (z.B. Label, Pflegeminuten, FRP-Äquivalent) des Elements 'Armfixierung lösen' mit der ID 'IA2735'.

>  Zugriff auf alle [Phänomene](Phänomene) und ihre Ausprägungen, die dem Expertenstandard [Sturzprophylaxe](Sturzprophylaxe) zugeordnet sind.

>  Zugriff auf die ersten zwei Ebenen des Katalogs der [Körperorte](Körperorte) als Baumstruktur.







### Access via GET-Service (Default-Konfiguration)

Auf die Kataloge kann via definierter Abfragen (Access) zugegriffen werden, oder auch
über einen schneller Default-Zugriff über einen GET-Service. Dieser ist im Kapitel [Get-Tree](get) näher beschrieben.

### Access via POST-Service (JSON-Based-Konfiguration)

Jede über [GET](get) erreichte Anfrage, sowie alle genauer spezifizierten Access-Anfragen werden über eine [Query](Query) spezifiziert und über [POST](post) abgefragt.