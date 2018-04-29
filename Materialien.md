# Problemszenario: Melanie sucht gleichgesinnte Gamer
Melanie sucht gleichgesinnte Gamer

Melanie spielt regelmäßig Videospiele. Wenn sie allerdings nicht weiter kommt, ist die Suche nach Lösungen oder Tipps ziemlich aufwändig und oft genug stößt sie dabei nichtsahnend auf Spoiler, was ihr dann den weiteren Spielverlauf verdirbt. Im Freundeskreis hat sie leider niemanden, den sie nach Hilfe fragen oder mit dem sie sich austauschen kann. Zudem würde sie zu gerne Personen oder Gruppen kennenlernen, mit denen sie gemeinsam spielen kann, denn immer nur alleine zu spielen ist auf Dauer langweilig. Bei Multiplayer-Games ist es ihr häufig passiert, dass sie Gilden beigetreten ist, die ganz andere Interessen und Ziele hatten als sie. Dementsprechend stellt es sich oftmals als schwierig heraus, innerhalb eines Spiels Gleichgesinnte zu finden.

# Domain model
[[https://github.com/plunata/WBA2SS18TorkEbelWreschino/wiki/images/Domain_model.jpg|alt=Domain Model]]

# Exposé
Die Kernkomponenten unseres Modells sind das Forum, der Chat und das User-Profil.
Das Forum besteht aus Subforen zu den einzelnen Spielen und Themen, in ihnen können User Beiträge verfassen. Die Beiträge erhalten automatisch generierte Metadaten um sie besser kategorisieren zu können. Zusätzlich können die Beiträge weiter über Tags spezifiziert werden um deren nutzen bzw. Thema nochmal abzugrenzen. Es steht zudem eine Funktion bereit mit der man über neue Benachrichtigungen innerhalb markierte Subforen und neue Beiträge mit markierten Tag informiert wird. Diese Funktion wird als „abonnieren“ bezeichnet.
Die Chatfunktion soll es dem Nutzer ermöglichen in Echtzeit mit anderen Nutzern zu kommunizieren. Man kann einen direkten Chat mit einem gewählten Nutzer oder mehreren starten.
Den von Nutzern versendeten Nachrichten werden ebenfalls generierte Metadaten hinzugefügt wie z.B. Absendedatum. In Chats mit mehreren Nutzern kann ein Mitglied in einer Nachricht explizit erwähnt werden um diesem eine Meldung über die Erwähnung zukommen zu lassen.
Den letzte Kernpunkt stellt das User-Profil dar.
Im Profil können Informationen wie Interessen, Fähigkeiten, Hobbys, Erfahrungen etc. angegeben werden. Man kann hier ebenfalls seine abonnierten Tags und Beiträge verwalten sowie präsentieren.
All diese Inhalte können dann abhängig von den Privatsphäreeinstellungen des Besitzers von allen anderen Nutzern oder nur von den als Freunden markierten Nutzern eingesehen werden.

# Proof of Concept 
[[https://github.com/plunata/WBA2SS18TorkEbelWreschino/wiki/documents/PoC_Steam.pdf|alt=PoC Steam]]