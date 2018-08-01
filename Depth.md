# Suchtiefe (depth)

Die Suchtiefe begrenzt die Ausgabe auf eine bestimmte Menge von Elementen. Bei Listen und grundsätzlich bei [Search](search), [Proposal](proposal), [Correlation](correlation) und deren Ableitungen gibt *depth* als Attribut des SenseQuery an, auf wie viele Ergebnisse die Rückgabe beschränkt werden soll. Die Ergebnisse werden nach Relevanz sortiert, es werden also bei *depth=20* stets die 20 relevantesten Ergebnisse zurückgegeben.

Beim Service [Access](access) können Ergebnisse auch als Baum angefragt werden. Hier bestimmt *depth*, wie viele Ebenen abwärts vom abgefragten Element dem Ergebnis angefügt werden.

Bei *depth=0* wird ignoriert und der NKS gibt den den vollständigen Baum, bzw. die gesamte Liste zurück.

## Code-Beispiele

[Test](access-test) Abfrage des Interventionsordner IF138 und seiner Kinder als Baumstruktur (ACC000_00_01).<br/> Wichtig ist, dass für einen vollständigen Baum sowohl InterventionOrdner, als auch InterventionStructure als Targets enthalten sind. Das Attribute *depth* spezifiziert, wie weit der Baum aufgeblättert wird, ausgehend vom Wurzelelement IF138:

```
{
  "order": "tree",
  "mode": 0,
  "depth": 1,
  "targetSet": [
    {
      "listIndex": 0,
      "cName": "InterventionStructure",
      "score": "0.0",
      "apenioStorno": false
    },
    {
      "listIndex": 0,
      "cName": "InterventionOrdner",
      "score": "0.0",
      "apenioStorno": false
    }
  ],
  "attributes": [],
  "combinatedConcept": [
    {
      "listIndex": 0,
      "cName": "IF138",
      "score": "0.0",
      "apenioStorno": false,
      "structures": []
    }
  ],
  "text": ""
}
```

**Ausgabe** mit *depth=1* enthält das Element IF138 und seine direkten Kinder:

```
 root ResonseRoot (Response Root Element)
. I2.3 IF138 (Gespräche führen)
.. I2.3.13 IF185 (Gesprächspartner organisieren)
.. I2.3.10 IF624 (Kriseninterventionsgespräch führen)
.. I2.3.10 IF182 (Interdisziplinäre Besprechungen)
.. I2.3.35 IA3442 (Triggerliste erstellen und besprechen)
.. I2.3.12 IF184 (Kriseninterventionsgespräch führen)
.. I2.3.30 IA3439 (Frühwarnzeichen besprechen)
.. I2.3.20 IF620 (Patienten- / Angehörigengespräche führen)
.. I2.3.9 IF186 (Disziplinäre Besprechungen)
.. I2.3.12 IA1016 (Erfahrungen mit durchgeführten Maßnahmen, Empfindungen besprechen)
.. I2.3.5 IF621 (Disziplinäre Besprechungen)
.. I2.3.15 IA1017 (Lösungsmöglichkeiten für die Umsetzung von Pflegemaßnahmen besprechen)
.. I2.3.9 IF623 (Interdisziplinäre Besprechungen)
.. I2.3.20 IA2631 (Über belastende Emotionen während der akuten Krankheitsphase sprechen)
.. I2.3.11 IF183 (Patienten- / Angehörigengespräche führen)
```

**Ausgabe** mit *depth=2* enthält das Element IF138 und seine direkten Kinder, sowie deren Kinder:

```
root ResonseRoot (Response Root Element)
. I2.3 IF138 (Gespräche führen)
.. I2.3.5 IF621 (Disziplinäre Besprechungen)
... I2.3.5.8 IA1070 (Kurzes mündliches Verlegungsgespräch führen)
... I2.3.5.2 IA2389 (Aktuelle Probleme im Team besprechen)
... I2.3.5.5 IA1071 (Dienstübergabe durchführen)
... I2.3.5.6 IA1069 (Disziplinäre Fallbesprechung durchführen)
... I2.3.5.10 IA1022 (Pflegevisite durchführen)
.. I2.3.11 IF183 (Patienten- / Angehörigengespräche führen)
... I2.3.11.3 IF188 (Gespräche mit Angehörigen / Bezugspersonen führen)
... I2.3.11.2 IF187 (Gespräche mit Bewohner/Patient führen)
... I2.3.11.1 IF625 (Gespräche mit Angehörigen / Bezugspersonen führen)
... I2.3.11.34 IA2999 (Gespräch mit Unterstützung eines Dolmetschers führen)
... I2.3.11.3 IF626 (Gespräche mit Bewohner / Patient führen)
... I2.3.11.4 IF189 (Gespräche mit Eltern führen)
.. I2.3.9 IF623 (Interdisziplinäre Besprechungen)
.. I2.3.12 IF184 (Kriseninterventionsgespräch führen)
.. I2.3.12 IA1016 (Erfahrungen mit durchgeführten Maßnahmen, Empfindungen besprechen)
.. I2.3.10 IF182 (Interdisziplinäre Besprechungen)
... I2.3.10.7 IA1061 (Helfendes Gespräch führen)
... I2.3.10.11 IA1063 (Krisengespräch führen)
... I2.3.10.3 IA2220 (ausführliche interdisziplinäre Maßnahmenplanung)
... I2.3.10.5 IA1062 (Gespräch zur Konfliktmediation führen)
... I2.3.10.10 IA1064 (Konfliktgespräch führen)
.. I2.3.20 IF620 (Patienten- / Angehörigengespräche führen)
.. I2.3.20 IA2631 (Über belastende Emotionen während der akuten Krankheitsphase sprechen)
.. I2.3.13 IF185 (Gesprächspartner organisieren)
.. I2.3.9 IF186 (Disziplinäre Besprechungen)
... I2.3.9.10 IA1020 (Kurze Arztvisite begleiten)
... I2.3.9.8 IA1019 (Kurze interdisziplinäre Maßnahmenplanung durchführen)
... I2.3.9.7 IA1018 (Interdisziplinäre Fallbesprechung durchführen)
... I2.3.9.5 IA1021 (Ausführliche Arztvisite begleiten)
.. I2.3.30 IA3439 (Frühwarnzeichen besprechen)
.. I2.3.15 IA1017 (Lösungsmöglichkeiten für die Umsetzung von Pflegemaßnahmen besprechen)
.. I2.3.10 IF624 (Kriseninterventionsgespräch führen)
.. I2.3.35 IA3442 (Triggerliste erstellen und besprechen)

```

