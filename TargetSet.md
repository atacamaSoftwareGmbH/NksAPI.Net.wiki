# Kataloge, Zielmengen, Strukturelemente

Grundsätzlich jedes Element im semantischen Netz des NKS kann als TargetSet gewählt werden. Bestimmte Elemente haben jedoch Eigenschaften, die sie als besondere strukturgebende Mengen auszeichnen:

* **Kataloge** in der Basishierarchie der Ontologie (Abbildung ⬜)
* **Ordner** in der Hierachie der Kataloge (Abbildung ⚪)
* [Strukturelemente](structures)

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

**Konzepte** 🔺 sind stets genau einer Kategorie ⬜ zugeordnet und haben ein Elternelement aus der Menge der **Ordner** ⚪.
![cat_view](https://user-images.githubusercontent.com/31239752/40720315-9e3d5074-6416-11e8-8f6f-79ad6d39ce1c.PNG)
