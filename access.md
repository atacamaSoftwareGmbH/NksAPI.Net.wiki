Access umfasst alle Services, die einen direkten Zugriff auf Elemente oder Mengen von Elementen des NKS ermöglichen. 

**Access via GET-Service (Default-Konfiguration)**

Auf die Kataloge kann via definierter Abfragen (Access) zugegriffen werden, oder auch
über einen schneller Default-Zugriff über einen GET-Service. Dieser ist im Kapitel [Get-Tree](get) näher beschrieben.

**Access via POST-Service (JSON-Based-Konfiguration)**

Jede über [GET](get) erreichte Anfrage, sowie alle genauer spezifizierten Access-Anfragen werden über eine [Query](Query) spezifiziert und über [POST](post) abgefragt.