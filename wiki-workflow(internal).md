# Wiki-Workflow
## Anlegen einer neuen Wiki-Seite
Wir navigieren zum [Nks-Wiki](https://gitlab01.corp.atacama.de/nks/NksMain/wikis/home) dort wählen wir den Button 
![2018-06-01 11_06_23-home wiki nks _ nksmain gitlab](https://user-images.githubusercontent.com/31239752/40832539-dab8c5f8-658b-11e8-84ed-df8d86762f35.png)
Dort wählt man einen Namen für die neue Seite und bestätigt mit dem Button ![2018-06-01 11_08_06-home wiki nks _ nksmain gitlab](https://user-images.githubusercontent.com/31239752/40832652-162db29c-658c-11e8-8899-08622f9ce926.png)
Hier kann man nun das Format "Markdown" wählen, welches bereits Ausgewählt sein sollte. Im Textfeld "Content" kann 
nun mit dem Anlegen des Artikels mit Hilfe von Markdown begonnen werden. Anschließend wird der Artikel mit dem Button 
![2018-06-01 11_08_06-home wiki nks _ nksmain gitlab](https://user-images.githubusercontent.com/31239752/40832652-162db29c-658c-11e8-8899-08622f9ce926.png)
gespeichert. Auf einen Artikel kann man über einen Link verweisen. 
```
[Name-des-Links](name-des-Artikels)
```
## Externe/Interne Markierung von Dateien
Interne Dateien sollten nach folgendem Schema aufgebaut werden:
{dateiname}(internal)

## Bild in Artikel einfügen
Um Bilder in einem Wikieintrag einzufügen, müssen sie zunächst bei Github hochgeladen werden. Dafür navigieren wir zu
 den [Github-Issues](https://github.com/atacamaSoftwareGmbH/NksAPI.Net/issues/new). Dort ziehen wir das entsprechende
  Bild in das Kommentartextfeld.
 
  ![2018-06-01 10_58_56-new issue atacamasoftwaregmbh_nksapi net](https://user-images.githubusercontent.com/31239752/40832042-d5d4e518-658a-11e8-991e-23d36f65cf10.png)
  
  Dort erhält man direkt einen entsprechenden Markdown-Code welcher direkt in den Wiki-Text eingefügt werden kann.
  
  ![2018-06-01 11_01_13-new issue atacamasoftwaregmbh_nksapi net](https://user-images.githubusercontent.com/31239752/40832174-2187656c-658b-11e8-89b2-a7c101c241c1.png)

Das Fenster kann dann geschlossen werden falls man keine weiteren Bilder hochladen möchte, das Issue sollte nicht 
gespeichert/submitted werden.

## Verwaltung über Git
Zunächst müssen wir das Repository von Gitlab beziehen dies geschieht mit dem Befehl:

```
git clone git@gitlab01.corp.atacama.de:nks/NksMain.wiki.git
```

Wir navigieren in den Ordner des Repositories und fügen den Remote von Github hinzu:

```
cd NksMain.wiki/
git remote add github git@github.com:atacamaSoftwareGmbH/NksAPI.Net.wiki.git
```

Um nun einen neuen Branch mit dem Inhalt des Github-Wikis anzulegen benötigen wir folgende Befehle:
```
//Ziehe Informationen vom Remote github
git fetch github
//Erstelle neuen Branch github vom github-Remote/Masterbranch
git checkout -b github github/master
```

Um nun den Stand des Gitlab-Wiki auf den des Github-Wikis zu kopieren müssen wir diesen Rebasen, man wechselt dazu 
auf den github-Branch und führt ein Rebase auf den master-Branch aus:

```
//Wechsel zu Branch github
git checkout github
//Führe ein Rebase vom master- auf den github-Branch aus
git rebase master
```

Mögliche Konflikte werden Behoben und Commitet. Dann kann der github-Branch wieder auf Github gepusht werden:

```
//Push auf den gitub-Remote vom github- zum master-Branch
git push github github:master
```
