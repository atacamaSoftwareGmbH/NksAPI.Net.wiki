# Aktuelle Server & Versionen

Folgende Tabelle gibt einen Überblick über den Status derzeit installierter NKS-Versionen an. Ein Klick auf die Grafik in der 3. Spalte leitet auf den State-Service des jeweiligen NKS weiter. Ist dieser State nicht erreichbar, so ist der NKS nicht online (Service nicht deployed, Jboss oder VM nicht gestartet). Anderenfalls gilt der NKS-State-Service vor der hier angezeigten Grafik.

| Name | Url | Status | Kommentar | CC-T |
| ------ | ------ | ------ | ------ | ------ | 
| **Trunk (deprecated)** | apenioapp01:18080 | [![](http://apenioapp01:18080/NksService/rest/state/badge/general)](http://apenioapp01:18080/NksService/rest/state)<br>[![](http://apenioapp01:18080/NksService/rest/state/badge/wdb)](http://apenioapp01:18080/NksService/rest/state)<br>[![](http://apenioapp01:18080/NksService/rest/state/badge/version)](http://apenioapp01:18080/NksService/rest/state) | Neuste Version | (T) |
| **Test (next Fix/next Release)** | apenioapp02:19080 | [![](http://apenioapp02:19080/NksService/rest/state/badge/general)](http://apenioapp02:19080/NksService/rest/state)<br>[![](http://apenioapp02:19080/NksService/rest/state/badge/wdb)](http://apenioapp02:19080/NksService/rest/state)<br>[![](http://apenioapp02:19080/NksService/rest/state/badge/version)](http://apenioapp02:19080/NksService/rest/state) | Release/Fix Kandidat | (T) |
| **Stable** | apenioapp02:18080 | [![](http://apenioapp02:18080/NksService/rest/state/badge/general)](http://apenioapp02:18080/NksService/rest/state)<br>[![](http://apenioapp02:18080/NksService/rest/state/badge/wdb)](http://apenioapp02:18080/NksService/rest/state)<br>[![](http://apenioapp02:18080/NksService/rest/state/badge/version)](http://apenioapp02:18080/NksService/rest/state) | Letztes Release/Fix | (T) |
| **Dev (NG)** (PosiThera-Server) | te0001:19080 | [![](http://te0001:19080/NksService/rest/state/badge/general)](http://te0001:19080/NksService/rest/state)<br>[![](http://te0001:19080/NksService/rest/state/badge/wdb)](http://te0001:19080/NksService/rest/state)<br>[![](http://te0001:19080/NksService/rest/state/badge/version)](http://te0001:19080/NksService/rest/state) | Version aus dem developer-branch | (T) |
| **Release Candidate** | te0001:20080 | [![](http://te0001:20080/NksService/rest/state/badge/general)](http://te0001:20080/NksService/rest/state)<br>[![](http://te0001:20080/NksService/rest/state/badge/wdb)](http://te0001:20080/NksService/rest/state)<br>[![](http://te0001:20080/NksService/rest/state/badge/version)](http://te0001:20080/NksService/rest/state) | Nächste Version | (T)|
| **TestServer** | te0001:22080 | [![](http://te0001:22080/NksService/rest/state/badge/general)](http://te0001:22080/NksService/rest/state)<br>[![](http://te0001:22080/NksService/rest/state/badge/wdb)](http://te0001:22080/NksService/rest/state)<br>[![](http://te0001:22080/NksService/rest/state/badge/version)](http://te0001:22080/NksService/rest/state) | NKS Version 1.8.x (KIS) | (T)|

**Trigger Consistence at te0001:20080:**
http://te0001:20080/NksService/rest/access/trigger/consistence

**Trigger Consistence at te0001:22080:**
http://te0001:22080/NksService/rest/access/trigger/consistence

**Trigger Consistence at apenioapp02:18080:**
http://apenioapp02:18080/NksService/rest/access/trigger/consistence

**Trigger Consistence at apenioapp02:19080:**
http://apenioapp02:19080/NksService/rest/access/trigger/consistence