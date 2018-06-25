Für automatisierte Tests gegen die Schnittstelle steht eine Methode zur Interpretation von
Test-Pattern-Files zur Verfügung. Test-Pattern-Files sind *.CSV Dateien, die wie folgt aufgebaut sein müssen:

**Reihen 1-4: Metadaten**
*B1* enthält die [Suchtiefe (depth)](Depth) und *D1* den Modus der [Query](Query). Die Zelle *B2* enthält 
'TRUE', wenn die Ergebnisse erwartet werden, 'FALSE' wenn die Ergebnisse nicht erwartet
werden, heißt die Elemente dürfen nicht in der Ergebnisliste enthalten sein.

**Reihen 5-m: Testfälle**
Jede Reihe in der Tabelle enthält einen Test, in dem die [Anfrage](Query) mit folgenden Werten befüllt wird:

*  Spalte A: [Eine Zielmenge (TargetSet)](TargetSet) 
*  Spalte B: [Suchtext](search-text) (optional)
*  Spalte C: [Ein kombiniertes Konzept](Combinations) (optional)
*  Spalte D: [Ein Attribut](attributes) (optional)
*  Spalte E: [Ein Strukturelement](TargetSet) (optional)
*  Ab Spalte F: Erwartete Elemente

![Test-Datei-Struktur](/uploads/fc4e8fb772de860ef53edc289d6c29f5/Test-Datei-Struktur.PNG)

**Hinweise zur Verwendung in der Testumgebung**

Um aussagekräftige Tests für Services zu entwickeln ist dringend zu empfehlen die Tabellen immer vorweg gegen den Service [Access über POST](access) zu testen. Schlagen hier Fälle fehl, ist der Zugriff auf Elemente aus der Erwartungsmenge nicht möglich. Jeder Test gegen einen komplexeren Service (z.B. [Proposal](proposal)) wird deswegen fehlschlagen. 

**Liste mit File-Tests zur Überprüfung der Kataloge**

```  
...\TEST_RES\ACE_APP_CAT_L.csv
...\TEST_RES\ACE_BOD_CAT_L.csv
...\TEST_RES\ACE_CAU_CAT_L.csv
...\TEST_RES\ACE_CPB_CAT_L.csv
...\TEST_RES\ACE_CPL_CAT_L.csv
...\TEST_RES\ACE_INT_CAT_L.csv
...\TEST_RES\ACE_PHE_CAT_L.csv
...\TEST_RES\ACE_PKM_CAT_L.csv
...\TEST_RES\ACE_SHA_CAT_L.csv
...\TEST_RES\STR_APP_CAT_L.csv
...\TEST_RES\STR_BOD_CAT_L.csv
...\TEST_RES\STR_CAU_CAT_L.csv
...\TEST_RES\STR_IBU_CAT_L.csv
...\TEST_RES\STR_INT_CAT_L.csv
...\TEST_RES\STR_PHE_CAT_L.csv
```

## Ergebnis-Datei (Schema)

Die Dateien werden in Service-Spezifische Ordner auf dem lokalen Dateisystem des Clients abgespeichert. Für das lokale System können die Pfade als Konstanten in der Klasse *TestNamespaces* definiert werden:

```
/** Root-Ordner des aktuuellen Test-Output (lokales System) */
public static String TEST_OUTPUT = "C:/TEST1_8";

/** Ordner zum Output Tests ACC */
public static String TEST_TEXT_SEARCH_OUTPUT = "/ACCESS_FASSADE/";
	
/** Ordner zum Output Tests CAT */
public static String TEST_ACCESS_OUTPUT = "/CAT_FASSADE/";
```

Die Output-Dateien heißen wie ihre Input Vorlage, ergänzt durch ein (OK), bzw. (FAIL) falls alle Testfälle positiv, oder mindestens ein Testfall gescheitert ist:

```
.../ACE_BOD_CAT_L(OK).csv
.../ACE_BOD_CAT_L(FAIL).csv
```

Beispiel Inhalt einer Datei (Tabelle als *.CSV) mit mindestens einem fehlgeschlagenem Test:

```
219;HilfsmittelOrdner;Bade- / Wa;;;, ;FAIL;HA386;
272;HilfsmittelOrdner;Sessel/Mob;;;, ;FAIL;HA304;
364;HilfsmittelOrdner;Öl/Wasser;;;, ;FAIL;HA422;
368;HilfsmittelOrdner;Wasser/Öl;;;, ;FAIL;HA423;
543;HilfsmittelOrdner;Wasser/Min;;;, ;FAIL;HA641;
653;HilfsmittelOrdner;Hand-/Gehs;;;, ;FAIL;HA745;

Cases;764;SUM OK;758;SUM FAIL;6
```


