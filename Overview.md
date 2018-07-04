# Überblick Rest Services

![nks_care_modules](/uploads/4d1b3e95bdebdd96782d8193bdbe4b15/nks_care_modules.PNG)

> Mit dem apenio NKS ist umfassendes [Expertenwissen](apenio%20&reg;) zentral über eine moderne Schnittstelle verfügbar sowie praxisnah und nutzerfreundlich aufbereitet. Das intelligente System entlastet die Pflege bereits bei der Dokumentation wirkungsvoll. Dabei spielt es keine Rolle, welche Fachsprache und welche Pflegeklassifikation verwendet wird. Je nach Anforderung kann für die Dokumentation und Planung eine geeignete Klassifikation genutzt werden.  

Abfragen an den NKS sind für einfache Zugriffe auf Elemente, Daten oder Strukturen über [GET](get) möglich. Äquivalente Abfragen, die mit Kontextinformationen (z.B. Patientenmerkmalen) spezifiziert werden, sowie komplexe und logische Abfragen werden in einem [Abfrageobjek (Query)](Query) formuliert und an die entsprechende Adresse via [POST](POST) abgesetzt.


![Service-Struktur](/uploads/7ec9f8c8071bb5e9b6a10b440741fd2d/Service-Struktur.PNG)

```mermaid
graph TD;
    A-->[B](access);
    A-->C;
    [B]-->D;
    C-->D;
 ```