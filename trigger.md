# Debug-Trigger
Um das Debug-Logging zu aktivieren muss der NKS zunächst in den Debugmodus versetzt werden.  

**Adresse des Service:**
```
http://{server:port}/NksService/rest/v2/trigger/debug  
```
Durch mehrmaliges Aufrufen des Services kann der Debugmodus an- bzw. ausgeschalten werden.
# Remote-Logging

## Die letzten 10 Zeilen des Logs
Um die letzten 10 Zeilen des Logs betrachten zu können existiert ein Service der diese einem zur Verfügung stellt.

**Adresse des Service:**
```
http://{server:port}/NksService/rest/v2/trigger/debug/log  
```
## Paging des Logs

Um beliebige Zeilen des Logs anzeigen zu lassen existiert ein Service in welchem der Startpunkt und die Zeilenzahl definiert werden kann.  

**Adresse des Service:**
```
http://{server:port}/NksService/rest/v2/trigger/debug/log/{begin}/{size} 
```
Der Parameter "begin" gibt dabei die Zeile(Rückwärts vom Dateiende) an, mit welcher begonnen wird. Der Parameter "size" bestimmt die Zahl der Zeilen die angezeigt werden sollen.