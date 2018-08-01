## Elemente eines Katalogs 

Mit Elementen (auch 'Entries' oder 'Konzepte' genannt) sind meist die komplexen semantische Konzepten der Pflegefachsprache apenio® und ihrer Erweiterungen gemeint. Sie können immer auch gleichzeitig [Strukturelemente](structures) und durch verschiedene Relationen miteinander verbunden sein. 

Durch die Relation 'hasCat', welche fest im SenseEntry-Objekt als Feld 'cat' verankert ist, ist jedes dieser Elemente genau einem Katalog zugeordnet. In diesen Katalogen können die Elemente über eine hierarchische Struktur
gefunden werden. Die möglichen Kataloge sind folgende: 

| catalog, GET-Path | Lemma, cName         | T-I | Bedeutung                        |
| :-----------      | :------------------- |:---:|:---------------------------------|
| interventions     | InterventionOrdner   | 00  | [Interventionen](Interventionen) | 
| phaenomenons      | AssessmentOrdner     | 01  | [Phänomene](Phänomene)           |
| shapes            | PhaenomenOrdner      | 02  | Ausprägungen der Phänomene       | 
| causes            | UrsacheOrdner        | 03  | [Ursachen](Ursachen)             |
| bodylocations     | KoerperOrdner        | 04  | [Körperorte](Körperorte)         | 
| appliances        | HilfsmittelOrd ner   | 05  | [Hilfsmittel](Hilfsmittel)       | 

## Strukturen eines Katalogs

Die (reinen) Strukturelemente eines Katalogs stellen selbst keine semantischen Konzepte dar. Sie dienen lediglich der Herstellung einer Hierarchie oder sonstigen Ordnung und sind nicht über andere Relationen verbunden, als über 'hasChild' und 'hasParent'. Ihre Kategorien sind die folgenden:

| catalog           | Lemma, cName         | T-I | Bedeutung                        |
| :-----------      | :------------------- |:---:|:---------------------------------|
| interventions     | InterventionStructure| 06  | [Interventionen](Interventionen) | 
| causes            | UrsacheStructure     | 07  | [Ursachen](Ursachen)             |
| bodylocations     | KoerperStructure     | 08  | [Körperorte](Körperorte)         | 
| appliances        | HilfsmittelStructure | 09  | [Hilfsmittel](Hilfsmittel)       |

## Äquivalente Konzepte

Alle Elemente, die sich außerhalb der oben genannten Kategorien befinden und komplexe Konzepte sind, gehören zu einer Domäne außerhalb der Pflegefachsprache apenio®. Beispiele sind Konzepte aus ICD, OPS, Ontologien wie SNOMED oder Pflegerischen Klassifikationen wie LEP®. Soweit sie über entsprechende Lizenzen an das Netz des NKS angebunden sind, werden diese Elemente (wenn möglich) als Äquivalenzklassen zu passenden Elementen der Domäne apenio® behandelt. Diese Klassen ermöglichen den semantischen Zugriff, [Vorschläge](proposal) oder die Inferenz von [Korrelationen](correlation).
