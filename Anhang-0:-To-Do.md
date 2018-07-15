# Checkliste für das WBA2 Workshop Ergebnis

- [x] Es gibt eine sinnvolle **Projektdefinition**.  
- [x] Es wurde ein für die Projektdefinition adäquates **Domänenmodell** erstellt.  
- [x] Für den Dienstanbieter sind aus dem Problemszenario abgeleitete **Ressourcen** definiert. Die Konzepte Primärressource, Listenressource, Path-Paramater und Query-Parameter finden sich in der Ressourcendefinition. Die Definition der Ressourcen ist begründet, die REST Prinzipien (Constraints) sind beachtet und ggfs. sind Alternativen diskutiert.  
- [x] **Domänenmodell** und **Ressourcendefintion** sowie ggfs. **Topicdefinitionen** wurden interaktiv verbessert während das Verständnis für Projekt und Domäne wächst.  
- [x] Für den Dienstnutzer ist eine eigene **Anwendungslogik** und ggfs. **Datenhaltung** vorgesehen, die zumindest in den für das Problemszenario relevanten Aspekten umgesetzt ist. Auf **Fehlersituationen** des Dienstanbieters wird sinnvoll reagiert.  
- [x] Durch das Problemszenario begründet wird von der Anwendungslogik ein **externer Web Service** benutzt.  
- [x] Es ist erstrebenswert, dass für den Dienstanbieter eine für die Projektdefinition sinnvolle **Anwendungslogik** vorgesehen ist.  
- [x] Für die Ressourcen ist die Semantik der **Verben** definiert und zumindest in zentralen Punkten umgesetzt. Auf Fehlersituationen wird sinnvoll unter möglichst reichhaltiger Ausnutzung der **http Status Codes** reagiert.  
- [x] Es ist erstrebenswert, dass auch die **Hypermedia Konzepte** zum Einsatz kommen (Richardson Level 3).  
- [x] Durch das Problemszenario begründet wird eine **Publish/Subscribe** Kommunikation realisiert und es gibt eine **Topic Modellierung** dafür.  
- [x] Dienstnutzer und Dienstanbieter werden auf einem **verteilten Hardwaresystem** vorgeführt: d.h., dass entweder der Dienstanbieter über einen entsprechenden Dienst im Web „deployed“ wird, oder zwei Computer lokal über ein adhoc Netzwerk verbunden werden.  
- [x] Die Anteile der einzelnen Teammitglieder an dem Ergebnis sind in einer **Arbeitsmatrix** dokumentiert und sind im Einklang mit dem Github Commit Protokoll.  
  
Quelle: [Link](https://th-koeln.sciebo.de/s/I8Kk1OuCEkzM3Za#pdfviewer)  


***


# ToDo Liste
### 09. May - 27. May
- [x] ~~REST-Spezifikationen überarbeiten:~~
  - [x] ~~HTTP Statuscodes Tabelle ergänzen~~
  - [x] ~~Querys umbenennen~~
  - [x] ~~Event "Teilnahme-Voraussetzungen" bzw Tags bereden~~
  - [x] ~~"Games" in Ressourcen hinzufügen~~ 
- [x] ~~Einleitung schreiben - _(Natalie)_~~
- [x] ~~READ.ME überarbeiten: Professoren info hinzufügen, Wiki im READ.ME verlinken - _(Aaron)_~~
- [x] ~~SRP-Analyse überarbeiten - _(Natalie)_~~
- [x] ~~Proof of Concept/API Analyse~~
  - [x] ~~PoC von Steam API überarbeiten - _(Aaron)_ ( [Vorlage](https://www.medieninformatik.th-koeln.de/w/Proof_of_Concept) )~~
  - [x] ~~API Analyse von IGDB erstellen - _(Natalie)_~~
- [x] ~~Dienstgeber REST-Programmierung für:~~
  - [x] ~~Users - _(Natalie)_~~
  - [x] ~~Games - _(Natalie)_~~
  - [x] ~~Events - _(Sergej u. Natalie)_~~
  - [x] ~~Gruppen - _(Aaron)_~~


### ab dem 28. May - 18. June
- [x] ~~Topic-Modellierung~~
  - [x] ~~Publish/Subscribe model erstellen - _(Aaron)_~~
  - [x] ~~Faye fuer Gruppensuche entwickeln - _(Aaron)_~~
- [x] ~~Package.json ueberarbeiten - _(Aaron)_~~
- [x] ~~Waterfall to save databases - _(Aaron)_~~
- [x] ~~Beschreibung Anwendungslogik - _(Natalie und Aaron)_~~
- [x] ~~Anwendungslogik programmieren - _(Aaron und Natalie)_~~
- [x] ~~Resourcendefintion REST fertig - _(Natalie und Aaron)_~~
- [x] ~~3 Use-Cases geschrieben - _(Natalie)_~~
- [x] ~~Programmcode dokumentieren - _(Aaron)_~~
- [x] ~~Programmcode dokumentieren - _(Natalie)_~~
- [x] ~~Dokumentation schreiben - _(Natalie)_~~

### ab dem 25. Juni - 2. Juli
- [x] ~~Deployment, Heroku - _(Natalie)_~~
- [x] ~~Überprüfung in Events und Groups, ob...~~ 
  - [x] ~~User existieren~~
  - [x] ~~Game existiert~~
- [x] ~~ID-Vergabe ggf. bearbeiten - _(Natalie und Aaron)_~~
- [x] ~~(ausführliche) Analyse unserer Anwendungslogik und Beschreibung dessen - _(Natalie)_~~
   - [x] ~~präziser formulieren (Kapitel Hypermedia, Validierung und Vorschläge überarbeiten, da nicht genau genug)~~
        - ~~Notiz zu Hypermedia: Repräsentation der Ressource wird geändert, nicht die Ressource selbst~~
- [x] ~~Hinzufügen von Hypermedia - _(Aaron)_~~
- [x] ~~Dokumentation sollte bearbeitet werden:~~
   - [ ] Warum Query-/Path-Parameter? - _(Natalie)_
   - [x] ~~Warum haben wir die Projektidee bearbeitet? - _(Natalie)_~~
   - [ ] Fazit & Pitfalls
   - [x] ~~Arbeitsmatrix~~
   - [x] ~~Topic-Modellierung überarbeiten - _(Aaron)_~~
   - [x] ~~Domänenmodell - Beschreibungen~~
   - [x] ~~Home (Links) bearbeiten~~
- [x] ~~Games Resource fixen - _(Aaron)_~~
- [x] ~~API Dokumentation erstellen - _(Aaron)_~~
   - [x] ~~API Dokumentation überarbeiten _(Natalie)_~~
       - [x] ~~JSON Struktur hinzufügen~~
- [x] ~~ask if we should change games~~

### ab dem 9. Juli - abgabe
- [x] ~~doku komplett durchgehen und fehler beheben~~