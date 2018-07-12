# Projektablauf und Meilensteine

### 09.04.18 Überlegungen zur Projektidee ✔️
### 16.04.18 Domänenmodellierung, SRP-Analyse ✔️
### 23.04.18 Proof of Concept, API-Analyse ✔️
### 30.04.18 REST-Modellierung (Dienstgeber) ✔️
### 28.05.18 Topic-Modellierung (Dienstnutzer) ✔️
### 18.06.18 Anwendungslogik-Beschreibung, Finale Ressourcendefinition, Vorführung des REST-Services ✔️
### 16.07.18 Erste Abgabe
### 30.08.18 Zweite Abgabe (Fehlerkorrekturen, Verfeinerungen, optionale Elemente)

&nbsp;

# Dokumentation

### Projekt Idee
Geplantes Szenario:<br>
Melanie spielt regelmäßig Videospiele. Wenn sie allerdings nicht weiter kommt ist die Suche nach Hilfe in Form von Lösungen, Tipps sowie Personen oder Gruppen mit denen sie zusammen spielen kann oft nicht so einfach.
Im Freundeskreis hat sie leider niemanden, den sie nach Hilfe fragen, sie sich austauschen oder spielen kann.
Und bei Multiplayer-Games ist es ihr häufig passiert dass sie Gruppen beigetreten ist die ganz andere Interessen und Ziele hatten als sie.
Dementsprechend stellt es sich oftmals als schwierig heraus, innerhalb eines Spiels Gleichgesinnte zu finden.  
Lösung: Gaming-Website mit Forum, Chat- und Profilfunktionen.  

Das Ürsprüngliche Konzept war noch nicht genau genug auf ein einzelnes Anwendungsszenario beschränkt, es wurde neu umformuliert
Problemszenario:<br>
Melanie spielt gerne Videospiele und möchte gerne ihre Mehrspieler-Spiele mit anderen Leuten spielen, hat aber keinen Bekannten im Freundeskreis der ihr Interesse am Gaming teilt. Online Foren sind ihr meist zu langsam und unpraktisch um Mitspieler zu finden. Manchmal ist ihre Zeit knapp und sie möchte ihre Zeit effektiv nutzen und schnell sehen können ob Gruppen nach Mitgliedern suchen oder sie selbst möchte nach Leuten suchen.

# Protokolle


&nbsp;

### Projekt Idee
#### 10.4.2018
- Erste Ideenfindung und Gruppenbesprechung
- Festlegung des Anspruchsszenarios für ein Gaming-Forum
- Geplantes Szenario erstellt


&nbsp;

### Kick-off Aufgaben
#### 14.04.2018
- Kick-off Aufgaben Blatt 1 Wird gefüllt mit Aufgaben Zeug
#### 21.04.2018
- Kick-off Aufgaben Blatt 2 Wird gefüllt mit Aufgaben Zeug


&nbsp;

### Überarbeitung des Problemszenarios
#### 23.04.2018
- Problemszenario Ueberarbeitet


&nbsp;

### Proof of Concept Steam
#### 23.04.2018
- Informationen ueber Steam API gesammelt
- PoC text verfasst v.1
- API anfrage zu einem Spiel programmiert
#### 29.04.2018
- PoC text erweitert v.2
- Code an PoC angepasst und erweitert


&nbsp;

### Domain Model
#### 16.04.2018
- erstellung des ersten Domain models
#### 23.04.2018
- final version des domain model erstellt
#### 30.04.2018
- erstellung der Concept map


&nbsp;

### Dienstgeber/ Dienstnutzer
#### 7.05.2018
- server ist lauffaehig und hoert auf einen Port
- eine erste funktionierende resource hinzugefuegt

#### 9.05.2018
- ToDo liste erstellt
- READ.ME ueberarbeitet
- REST Modellierung angepasst
- implamented Database funktionalaty

#### 15.05.2018
- first Restfull version for groups

#### 28.05.2018
- fixed package.json
- Database issue fixed with async waterfall
- REST API concept finished
- WiKi reworked

#### 4.06.2018
- changed id system (from self generating system to 'shortId' package)
- fixed package.json again

#### 5.06.2018
- fixed many issues
- added comments into the code
- created a console client 

#### 8.06.2018 - 11.06
- fixed issues for console client
- implamented GET/ DELETE for client
- fixed issues for GET/ DELETE/ PUT/ POST issues
- again package.json

#### 12.06.2018
- added login system to client
- fixed many issues on client and server

#### 19.06.2018
- changed id system back to start (better URIs)

#### 22.06.2018
- client no longer closing when editing an object in client
- system now checks if an user exist when creating a group/event
- added first faye tests

#### 24.06.2018
- the client is able to search for groups (system automaticly subscribes the user to get information about new created groups that match his search)
- fixed issue with checking for existing users

#### 27.06.2018
- added Hypermedia funktionalaty to games/groups/events and users
- fixed pub/sub model
- fixed games resource