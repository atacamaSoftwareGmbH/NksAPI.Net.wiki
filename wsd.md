# API: Wissendatenbank Schmerz und Demenz

## Suche

> Pfad: "NksService/rest/wdb"
>
> Methode: POST
>
> Antworttyp: JSON, XML

Hierüber kann eine Volltextsuche oder eine Kontextsuche angestoßen werden.
Dabei muss der Client eine XML-Struktur senden.

Die Parameter im XML-Root sind `lang` (für die Sprache),
`depth` (für die Anzahl der Suchergebnisse und
`requestFormat` (legt das Antwortformat fest).

Innerhalb des Root-Elements muss sich das Element `targetSet` befinden.
Dieses legt fest, welche Klassen durchsucht werden sollen.
Optional kann noch innerhalb des Root-Elements das Element `text` sein,
welches einen Suchstring enthalten kann

Beispiel:

- Durchsuchen aller Artikel (da `targetSet`->"ArtikelNachTaxonomie") nach dem Suchstring "Demenz" (da `text`->"Demenz"), der Ausgabe aller Ergebnisse (da `depth="0"`) und als Antwortformat JSON (da `requestFormat="JSON"`).

```xml
<senseQuery lang="de" depth="0" requestFormat="JSON" >
  <targetSet>
    <senseEntry cat="Artikel" cName="ArtikelNachTaxonomie" lang="de" />
  </targetSet>
  <text>Demenz</text>
</senseQuery>
```


- Kontextsuche nach Artikeln, die "Säugling" und "Schmerz" betreffen.

```xml
<senseQuery lang="de" depth="0" requestFormat="JSON">
  <targetSet>
    <senseEntry cat="Artikel" cName="S%C3%A4uglingAlter_" lang="de" />"
    <senseEntry cat="Artikel" cName="Schmerz_" lang="de" />
  </targetSet>
</senseQuery>
```

## Artikel abrufen

> Pfad: "NksService/rest/wdb/getArticle/{alias}"

> Methode: GET

> Antworttyp: JSON

Hier wird der Artikel mit der gesuchten Artikel-Id zurückgegeben.
`{alias}` entspricht hierbei der Artikel-Id.

## Artikelbaum

> Pfad: "NksService/rest/wdb/tree"
>
> Methode: GET
>
> Antworttyp: JSON

Hier erhält der Client die komplette Verzeichnisstruktur, in welcher die Artikel eingeordnet sind.

## Autotextvervollständigung

> Pfad: "NksService/rest/wdb/suggest/{text}[/{size}]"
>
> Methode: GET
>
> Antworttyp: JSON

Hier werden vorschläge für die Volltextsuche zurückgegeben.
`{text}` repräsentiert hierbei den Suchstring und `{size}` die Anzahl an Ergebnissen (optional).
Die Json-Antwort:

```json
{
    "suggestions": ["vorschlag0", "voschlag1", ...]
}
```

## Glossar

> Pfad: "NksService/rest/wdb/glossar"
>
> Methode: GET
>
> Antworttyp: XML

Hier wird eine Glossar im XML-Format mit folgender Struktur zurückgegeben:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<div class="mod_article block" id="xml-glossar">
  <glossar>
    <item id="abdomen">
      <titel>Abdomen</titel>
      <text><![CDATA[ <p>Bauch</p> ]]></text>
    </item>
    <item>
      ...
    </item>
    ...
  </glossar>
</div>
```