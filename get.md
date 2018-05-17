**Zugriff auf die Katalogstruktur des NKS GET-Service**

Wurzel der Servicestruktur ist:
*http://[server]:[port]/NksService/rest/v2/get/[cat]*

Kataloge des apenio NKS:
http://[server]:[port]/NksService/rest/v2/get/[catalog]

| catalog| Lemma | Beschreibung|
| :-----------  | :------ | ------------: |
| interventions | InterventionOrdner   |  pflegerische Intervention | 
| phaenomenons  | AssessmentOrdner   | Cell 9        |
| shapes        | PhaenomenOrdner   | Cell 3        | 
| causes        | UrsacheOrdner   | Cell 9        |
| bodylocations | KoerperOrdner   | Cell 3        | 
| appliances    | HilfsmittelOrdner   | Cell 9        | 


Beispiel Anfrage (Query-Test-Id: **ACC000_00**), Interventionen-Katalog:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/interventions

Beispiel Anfrage (Query-Test-Id: **ACC000_00_01**), Interventionen-Katalog, Element *IA123*:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/interventions/IA123

Beispiel Anfrage (Query-Test-Id: **ACC000_01_01**), Phenomen-Katalog, Element *PA100*:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/phenomenons/PA100
