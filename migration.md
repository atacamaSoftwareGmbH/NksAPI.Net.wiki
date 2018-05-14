Mit der NKS Version 1.8 erfolgt der Release des REST-Interface V2. Alle Services, die über die Schnittstelle bin Version 1.7.6 genutzt wurden, werden weiterhin unterstützt. Sie sind jedoch ebenfalls in der Version 2 (V2) vorhanden. Es wird empfohlen, V2 zu nutzen.

Migrationsübersicht (nur POST):
http://[server]:[port]/NksService/rest


| V1 | V2 | Semantic Change |
| -------- | -------- |-------- |
| /search          | /v2/search/catalog      | yes |
| /probabilities   | /v2/inference/p        | no |
| /contradictions  | /v2/inference/c        | no |
| /ltci            | /v2/lt/ltci            | no |
| /risk            | /v2/lt/risk            | no |
| /ahi             | /v2/search/ahi         | no |  
| /quip            | /v2/search/correlation  | yes |
| /proposal        | /v2/search/proposal     | yes |

Die Syntax und Semantik der Schnittstelle ist in der [Schnittstelle](interface) beschrieben.
