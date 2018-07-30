**Kataloge** sind immer auch gleichzeitig [Strukturelemente](structures):

| catalog, GET-Path | Lemma, cName         | T-I | Bedeutung                        |
| :-----------      | :------------------- |:---:|:---------------------------------|
| interventions     | InterventionOrdner   | 00  | [Interventionen](Interventionen) | 
| phaenomenons      | AssessmentOrdner     | 01  | [Phänomene](Phänomene)           |
| shapes            | PhaenomenOrdner      | 02  | Ausprägungen der Phänomene       | 
| causes            | UrsacheOrdner        | 03  | [Ursachen](Ursachen)             |
| bodylocations     | KoerperOrdner        | 04  | [Körperorte](Körperorte)         | 
| appliances        | HilfsmittelOrd ner    | 05  | [Hilfsmittel](Hilfsmittel)       | 

**Ordner** in der Basishierarchie strukturieren die Elemente eines Kataloges in einem 
Baum:

| catalog           | Lemma, cName         | T-I | Bedeutung                        |
| :-----------      | :------------------- |:---:|:---------------------------------|
| interventions     | InterventionStructure| 06  | [Interventionen](Interventionen) | 
| causes            | UrsacheStructure     | 07  | [Ursachen](Ursachen)             |
| bodylocations     | KoerperStructure     | 08  | [Körperorte](Körperorte)         | 
| appliances        | HilfsmittelStructure | 09  | [Hilfsmittel](Hilfsmittel)       | 
