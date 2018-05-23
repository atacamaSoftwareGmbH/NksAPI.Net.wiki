**Zugriff auf die Katalogstruktur des NKS GET-Service**

Wurzel der GET-Struktur:
```
http://[server]:[port]/NksService/rest/v2/get/
```


Auf der 1. Ebene können [Kataloge (TargetSet)](TargetSet) spezifiziert werden, oder auch bestimmte Elemente.
```
http://[server]:[port]/NksService/rest/v2/get/[target]/{tree, list}
```

Die Elemente sind in der Basisstruktur Endpunkte (Blätter, Leafs) oder sie haben weitere Kinder und stellen selber (auch) einen Ordner (Node) dar. 

Der Zugriff auf jedes Element kann direkt über seinen Bezeichner erfolgen. Wird der Parameter *tree *oder *list * nachgesetzt, werden die Kinder des Elements entweder als Baum oder als flache Liste abgerufen:

```
http://[server]:[port]/NksService/rest/v2/get/[name]/{tree, list}
```

Für die [Kataloge, Zielmengen (TargetSet)](TargetSet) können die Elemente speziell abgerufen werden, in dem das TargetSet in die URL eingefügt wird. Vorteil ist, dass die [Templates](templates) für die jeweiligen Typen jeweils definiert sind.

[GET-Test](get-test)

**Beispiele**

[GET-Test](get-test) GET000_00_00
Abruf aller Interventionen und Interventionen-Strukturen als Liste. 

```
http://te0001.corp.atacama.de:22080/NksService/rest/v2/get/InterventionOrdner/list
```