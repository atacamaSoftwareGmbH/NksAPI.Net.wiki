# Zugriff (Access) über GET

## Katalogstruktur des GET-Service

Root-Element der GET-Struktur:

```
http://[server]:[port]/NksService/rest/v2/get/
```


Auf der nächsten können zunächst [Kataloge (TargetSet)](TargetSet) spezifiziert, oder (wenn die ID bekannt ist) auch direkt einzelne Elemente abgerufen werden:

```
http://[server]:[port]/NksService/rest/v2/get/[target]/{tree, list}
```

Die Elemente sind in der Basisstruktur Endpunkte (Blätter, Leafs) oder sie haben weitere Kinder und stellen selber (auch) einen Ordner (Node) dar. 

Der Zugriff auf jedes Element kann direkt über seinen Bezeichner erfolgen. Wird der Parameter *tree *oder *list * nachgesetzt, werden die Kinder des Elements entweder als Baum oder als flache Liste abgerufen:

```
http://[server]:[port]/NksService/rest/v2/get/[name]/{tree, list}
```

Werden [Kataloge, Zielmengen (TargetSet)](TargetSet) im GET-Pfad spezifiziert wird auf [Templates](templates) für die jeweiligen Typen zurückgegriffen, die dem [Standard](default-templates) des jeweiligen Katalogs entsprechen. Diese enthalten meist detailliertere Informationen, als das globale Default-Template (z.B. Pflegeminuten bei [Interventionen](Interventionen) oder Skalierungen bei [Phänomenen](Phänomene))

[GET-Test](get-test)

## Code-Beispiele 

Anzeige aller [Interventionen](Interventionen) als Liste:

```
http://[server]:[port]/NksService/rest/v2/get/InterventionOrdner/list
```

Anzeige aller Ausprägungen als Baum:

```
http://[server]:[port]/NksService/rest/v2/get/PhaenomenOrdner/tree
```

Intervention 'IA123 (Salbentupfer auflegen)' abrufen. (Abfrage als **tree ** ist hier möglich, da es sich jedoch um ein Blatt handelt, wird lediglich ein Element zurückgegeben):

```
http://[server]:[port]/NksService/rest/v2/get/IA123/tree
```

Der Ordner 'IF50 (Ausscheidung)' gibt jedoch 10 Elemente zurück. 'IF50' selbst, sowie seine Kinder:

```
http://[server]:[port]/NksService/rest/v2/get/IF50/tree
```