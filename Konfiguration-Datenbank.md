Die Konfiguration der Datenbanken, mit denen sich ein apenio-NKS verbindet findet man hier:

*[SERVER_HOME]*\modules\de\atacama\apenio\nks\JdbcConfig.xml

![jdbcbeispiel](https://user-images.githubusercontent.com/31239752/40719943-6e952adc-6415-11e8-936c-e29dee0d7581.PNG)


|Element|Beschreibung|
|------|------|
|priority		| Wert 0 für die Datenbank, dessen Katalog mit dem NKS-Content konsistent gehalten werden soll (Wert darf nur einmal vergeben werden), sonst beliebiger numerischer Wert |
|label			| Name unter dem die Datenbank grführt werden soll (interne ID) |
|probabilityModel	| true, wenn diese Datenbank für ML verwendet werden darf (Wenn dies im NKS konfiguriert ist |
|mode			| *AkutPflege_* oder *LangzeitPflege_* |
|url, driver, username, password | Konfiguration der Datenbank |

**Hinweis zur Datenbank und Konsistenz:**

Die Inhalte des NKS werden stets konsistent gehalten mit der Datebank, deren Wert für priority 0 ist. Um ein System auf Konsistenz zu testen, sollten die apenio Datasource
und die Datenbank des NKS mit der priority=0 identisch sein.

Die apenio Datasource ist in der standallone.xml in der Wildfly-Installation zu finden:

![atandallone](https://user-images.githubusercontent.com/31239752/40719987-911023d2-6415-11e8-9f7d-1d87b469bab5.PNG)

Die Datasource ist apenioDS:

![apeniods](https://user-images.githubusercontent.com/31239752/40719989-932a65c4-6415-11e8-8533-8363aa1b2ab0.PNG)

Um die Konsistenz von NKS und apenio im laufenden Betrieb zu erzwingen, kann der Service

**http://[Server]:[Port]/NksService/rest/access/trigger/consistence**

aufgerufen werden. Sonst wird die Konsistenz im Lernintervall (meist 1x täglich) hergestellt, bzw. jeweils zum Start des NKS.

**Hinweise zum Test der Konsistenz**

1. apenio und apenio NKS sind auf der selben Datenbank konfiguriert (Bei NKS priority=0)
2. Nach dem bearbeiten von Inhalten in apenio muss ein Konsistenz-Trigger erfolgen. Entweder über einen Neustart des NKS, überschreiten des Lernintervalls oder manuellen Trigger (REST)
