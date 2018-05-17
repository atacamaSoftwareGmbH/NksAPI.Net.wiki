**Zugriff auf die Katalogstruktur des NKS GET-Service**

Wurzel der GET-Struktur:
```
http://[server]:[port]/NksService/rest/v2/get/[cat]
```


Auf der 2. Ebene können [Kataloge (TargetSet)](TargetSet) spezifiziert werden.
```
http://[server]:[port]/NksService/rest/v2/get/[catalog]
```


| catalog| Lemma | Beschreibung|
| :-----------  | :------ | :------------ |
| interventions | InterventionOrdner   |  [Interventionen](Interventionen) | 
| phaenomenons  | AssessmentOrdner   | [Phänomene](Phänomene)        |
| shapes        | PhaenomenOrdner   | Ausprägungen der Phänomene        | 
| causes        | UrsacheOrdner   | [Ursachen](Ursachen)        |
| bodylocations | KoerperOrdner   | [Körperorte](Körperorte)        | 
| appliances    | HilfsmittelOrdner   | [Hilfsmittel](Hilfsmittel)        | 


Beispiel Anfrage (Query-Test-Id: **ACC000_00**), Interventionen-Katalog:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/interventions

Beispiel Anfrage (Query-Test-Id: **ACC000_00_01**), Interventionen-Katalog, Element *IA123*:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/interventions/IA123

Beispiel Anfrage (Query-Test-Id: **ACC000_01_01**), Phenomen-Katalog, Element *PA100*:
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/phenomenons/PA100
