**Zugriff auf die Katalogstruktur des NKS GET-Service**

Wurzel der GET-Struktur:
```
http://[server]:[port]/NksService/rest/v2/get/
```


Auf der 2. Ebene können [Kataloge (TargetSet)](TargetSet) spezifiziert werden.
```
http://[server]:[port]/NksService/rest/v2/get/[target]
```

Das Target (TargetSet) Kann jedes einzelne Element des NKS sein. Bestimmte Elemente sind in der Basisstruktur Endpunkte (Leafs) oder sie haben weitere Kinder und stellen selber (auch) einen Ordner (Node). 

Der Zugriff auf jedes Element kann direkt über seinen Bezeichner erfolgen. Wird der Parameter *tree *oder *list * nachgesetzt, werden die Kinder des Elements entweder als Baum oder als flache Liste abgerufen:

```
http://[server]:[port]/NksService/rest/v2/get/[name]/{tree, list}
```

Für die Kataloge können die Elemente speziell abgerufen werden, in dem das TargetSet in die URL eingefügt wird. Vorteil ist, dass die [Templates](templates) für die jeweiligen Typen jeweils definiert sind.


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
