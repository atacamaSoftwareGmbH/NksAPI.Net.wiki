Die Konfiguration der Datenbanken, mit denen sich ein apenio-NKS verbindet findet man hier:

*[SERVER_HOME]*\modules\de\atacama\apenio\nks\JdbcConfig.xml
![jdbcBeispiel](/uploads/6c6db20fe72430a912fc86187c6aaef1/jdbcBeispiel.PNG)

|Element|Beschreibung|
|------|------|
|priority		| Wert 0 für die Datenbank, dessen Katalog mit dem NKS-Content konsistent gehalten werden soll (Wert darf nur einmal vergeben werden), sonst beliebiger numerischer Wert |
|label			| Name unter dem die Datenbank grführt werden soll (eine Art interne ID) |
|probabilityModel	| true, wenn diese Datenbank für ML verwendet werden darf (Wenn dies im NKS konfiguriert ist |
|mode			| *AkutPflege_* oder *LangzeitPflege_* |
|url, driver, username, password | Konfiguration der Datenbank |
