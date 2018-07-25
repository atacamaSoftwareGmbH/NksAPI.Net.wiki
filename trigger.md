# Debug-Trigger
Um das Debug-Logging zu aktivieren muss der NKS zunächst in den Debugmodus versetzt werden. Dies geschieht über einen Trigger, welcher über einen GET-Service erreichbar ist:  

**Adresse**
```
http://{server:port}/NksService/rest/v2/trigger/debug  
```
Durch mehrmaliges Aufrufen des Services kann der Debugmodus an- bzw. ausgeschalten werden.
# Remote-Logging

## Die letzten 10 Zeilen des Logs
Die Logs des NKS können über eine HTML-Seite eingesehen werden. Erreichbar sind die letzten 10 einträge über den Link:

**Adresse**
```
http://{server:port}/NksService/rest/v2/trigger/debug/log  
```
## Paging des Logs

Ein Paging wird über folgenden Link ermöglicht:  

**Adresse**
```
http://{server:port}/NksService/rest/v2/trigger/debug/log/{begin}/{size} 
```
Der Parameter "begin" gibt dabei die Zeile(Rückwärts vom Dateiende) an, mit welcher begonnen wird. Der Parameter "size" bestimmt die Zahl der Zeilen die angezeigt werden sollen.