In **apenio** können die Pflegephänomene, welche gemeinsame Merkmale und Eigenschaften teilen, in Kategorien gruppiert werden. Die Systematik dieser Kategorien orientierten sich an den bedürfnisorientierten Pflegemodellen. Sie können nach Vorschlägen von Expertinnen und Experten oder neuen theoretischen Arbeiten modifiziert werden.

Zudem sind die Inhalte von apenio kompatibel mit vielen verwendeten Modellen der Pflegepraxis, sie können entsprechend einem Pflegemodell der Benutzer modifiziert werden. Es handelt sich um eine anpassungsfähige, veränderbares System, welches Anwenderanforderungen folgen kann und soll.

**Pflegephänomene in apenio sind:** 

* Ausscheidung
* Kognition
* Bewegung/Mobilisation
* Kommunikation
* Bewusstsein
* Persönliches und soziales Umfeld
* Empfindungen/Gefühle
* Schlaf
* Ernährung
* Selbstpflege
* Haltung/ Verhalten
* Sicherheit
* Haut/Schleimhaut
* Vitalfunktionen
* Integrität
* Wahrnehmung / Sinneswahrnehmung

**Typen von Phänomenen:**

* **Zustands-Phänomenen**:
Diese Phänomene beschreiben den gegenwärtigen Grad von Gesundheitsproblemen, in dem sich eine Person zu einem bestimmten Zeitpunkt befindet, z.B. Zustand der Wunde.
* **Fähigkeits-Phänomenen**: Diese Phänomene beschreiben den Grad der Beeinträchtigung von Aktivitäten und Partizipation, welche die Bewältigung gesundheitlicher Herausforderungen im alltäglichen Leben ermöglichen oder behindern, z.B. Fähigkeit sich Wissen anzueignen.
* **Risiko-Phänomenen**: Diese beschreiben die Wahrscheinlichkeit, mit der eine mögliche gesundheitsbeeinträchtigende Situation eintreten kann, wenn entsprechende Faktoren vorhanden sind und keine pflegerischen Gegenmaßnahmen getroffen werden, z.B. Sturzrisiko. 

Den Typen "Zustand" und "Fähigkeit" sind Beurteilungsskalen und Ausprägungsgrade zugeordnet.
Risikophänome werden durch eine binäre Skalierung  (vorhanden / nicht vorhanden)  spezifiziert. Bei allen Fähigkeits- und Zustandsphänomenen wird der Grad der Beeinträchtigung durch eine Skalierung (keine bis schwerste Beeinträchtigung) markiert.

## Code-Beispiele

Phänomen-Objekt (Beipiel PA100):

```
{
  "warnings": [],
  "folders": [
    {
      "type": "entity",
      "listIndex": 1,
      "superType": "AssessmentOrdner",
      "cat": "AssessmentOrdner",
      "dom": "http://www.apenio.atacama.de/ta#",
      "cName": "PA100",
      "uri": "http://www.apenio.atacama.de/ta#PA100",
      "label": "Übelkeit",
      "multiLabel": [
        "Übelkeit"
      ],
      "labelMap": {
        "de": "Übelkeit",
        "DEP_EN": "",
        "DEP_FR": ""
      },
      "word": {},
      "score": "0.0",
      "noxGrade": "0",
      "signature": "P3.12",
      "parentSignature": "AssessmentOrdner",
      "apenioStorno": false,
      "objectRelation": {
        "Geringe Beeinträchtigung": [
          "PC2119",
          "PC315",
          "PC3481",
          "PC321"
        ],
        "hasShape": [
          "PC315",
          "PC327",
          "PC3483",
          "PC3482",
          "PC322",
          "PC3481",
          "PC2119",
          "PC2118",
          "PC3529",
          "PC321",
          "PC3530",
          "PC2121",
          "PC2120",
          "PC2589",
          "PC4289",
          "PC2114"
        ],
        "Schwere Beeinträchtigung": [
          "PC327",
          "PC3483",
          "PC322",
          "PC2121"
        ],
        "Mäßige Beeinträchtigung": [
          "PC2118",
          "PC3482",
          "PC2120",
          "PC2114"
        ],
        "Schwerste Beeinträchtigung": [
          "PC3529",
          "PC3530"
        ],
        "Keine Beeinträchtigung": [
          "PC2589",
          "PC4289"
        ]
      },
      "shapes": {
        "0": [
          "PC2589",
          "PC4289"
        ],
        "1": [
          "PC2119",
          "PC315",
          "PC3481",
          "PC321"
        ],
        "2": [
          "PC2118",
          "PC3482",
          "PC2120",
          "PC2114"
        ],
        "3": [
          "PC327",
          "PC3483",
          "PC322",
          "PC2121"
        ],
        "4": [
          "PC3529",
          "PC3530"
        ]
      },
      "shapeLabel": [
        "Keine Beeinträchtigung",
        "Geringe Beeinträchtigung",
        "Mäßige Beeinträchtigung",
        "Schwere Beeinträchtigung",
        "Schwerste Beeinträchtigung"
      ],
      "dataRelation": {
        "apeniophenomenonscat.createdBy": [
          "atacama"
        ],
        "apeniophenomenonscat.version": [
          "1"
        ],
        "apeniophenomenonscat.updatedBy": [
          "atacama"
        ],
        "apeniophenomenonscat.storno": [
          "0"
        ],
        "apeniophenomenonscat.apeniobackup": [
          "0"
        ],
        "apeniophenomenonscat.scalamaximum": [
          "4"
        ],
        "apeniophenomenonscat.basic": [
          "1"
        ],
        "apeniophenomenonscat.createdTime": [
          "2009-07-31 00:00:00.0"
        ],
        "apeniophenomenonscat.updatedTime": [
          "2010-02-05 14:08:08.023"
        ],
        "apeniophenomenonscat.scalavalue": [
          "0"
        ]
      },
      "entries": [],
      "relatedEntries": [],
      "interceptedEntries": {},
      "folders": [],
      "warnings": [],
      "abstracts": [],
      "titles": [],
      "fields": [],
      "cores": [
        "Übelkeit_"
      ],
      "targetsOfShape": [],
      "specialOfShape": [],
      "structures": [
        "Zustand_",
        "PopPflege_",
        "SIS3Krankheitsbezug_",
        "C4cPflege_",
        "LangzeitPflege_",
        "RehaPflege_",
        "VeraltetetKonzept",
        "AkutPflege_"
      ],
      "texts": [],
      "synWords": []
    }
  ],
  "requestFormat": "XML",
  "template": {
    "listIndex": 0,
    "superType": "",
    "cat": "",
    "dom": "",
    "cName": "template",
    "uri": "template",
    "label": "",
    "multiLabel": [
      ""
    ],
    "labelMap": {
      "de": ""
    },
    "score": "",
    "signature": "",
    "parentSignature": "",
    "apenioStorno": false
  }
}
```


Standard-Objekt einer Ausprägung (**Beispiel PC1234**):
```
{
  "warnings": [],
  "folders": [
    {
      "type": "entity",
      "listIndex": 0,
      "superType": "PA282",
      "cat": "PhaenomenOrdner",
      "dom": "http://www.apenio.atacama.de/ta#",
      "cName": "PC1234",
      "uri": "http://www.apenio.atacama.de/ta#PC1234",
      "label": "Wenige kleine Hämatome entlang der Naht",
      "multiLabel": [
        "Wenige kleine Hämatome entlang der Naht"
      ],
      "score": "0.0",
      "noxGrade": "-2",
      "signature": "P6.9.2.3",
      "parentSignature": "P6.9.2",
      "apenioStorno": false,
      "objectRelation": {}
    }
  ]
}
```
