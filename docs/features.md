# Features

Friendly-Helper richtet sich an deutschsprachige World-of-Warships-Spieler, Clans und Communitys. Der Bot beantwortet die schnelle Frage in Discord; die Webplattform liefert bei Bedarf den vollstaendigen Kontext.

## Spielerprofile

Mit `/profil` entsteht eine kompakte Spieleruebersicht mit:

- letztem bekannten Gefecht
- PvP-Gefechten und Siegrate
- FH-Rating und PR
- aktuellem Ranked-Rang
- meistgespieltem PvP-Schiff
- aktueller Form aus zwei nachvollziehbaren Datenstaenden
- direkten Links zu Top-10-Schaden, Rekorden, Ranked und Gesamtprofil

Ergaenzend stehen neun gespeicherte Statistikmodi, persoenliche Rekorde, Errungenschaften, Trefferwerte und gespielte Schiffe zur Verfuegung. Private oder fehlende Werte werden nicht als Nullwerte dargestellt.

## Schiffsdaten und Vergleiche

Friendly-Helper verbindet technische Schiffsinformationen mit Spielerstatistiken:

- Basisdaten, Bewaffnung, Verbrauchsmaterialien und Upgrades
- Vergleich zweier Schiffe derselben oder unterschiedlicher Klassen
- Spielerstatistik auf einem konkreten Schiff
- direktes Schiffduell zwischen zwei Spielern
- Top-Schaden und erweiterte Trefferwerte
- Schiffsranglisten und serverweite Schiffs-Meta

Schiffstats und Schiffduell koennen zwischen neun PvP-, PvE- und Clanvarianten wechseln. Bestaetigte Nullmodi bleiben sichtbar; unvollstaendige Daten werden klar gekennzeichnet.

## Clan-Funktionen

Clans erhalten eigene Profile und Werkzeuge fuer den Discord-Alltag:

- Mitgliederuebersichten mit Rolle und letztem Gefecht
- interne Top-10-Ranglisten nach verschiedenen Kennzahlen
- persoenlicher Rang eines Spielers im Clan
- Clanrekorde der aktuellen Mitglieder
- Clan-Wars- und Clan-Ranking-Auswertungen
- direkte Links zu Clanprofilen und Detailseiten

Das Clanduell stellt zwei Clans gegenueber, ohne rohe Summen als Leistungssieg zu verkaufen. Aktivitaetsquoten, typische Mitgliederwerte und Datenabdeckung werden getrennt gezeigt; private oder fehlende Daten zaehlen nicht als Null.

## Rankings und Ranked

Friendly-Helper bietet mehrere Einordnungen:

- Spieler-Ranglisten
- Clan-Rankings
- Schiffs-Meta mit Filtern
- aktueller oder historisch hoechster persoenlicher Ranked-Rang
- offizielle Rangabzeichen in Discord

Discord zeigt einen kompakten Ausschnitt und verlinkt auf die ausfuehrliche Webansicht.

## Server-Stats und Clan-Stats

Der Bot kann gesperrte Voice-Channels als laufende Statistik-Anzeige verwalten.

Server-Stats umfassen unter anderem:

- Mitglieder und Online-Status
- aktuell Spielende
- Anzahl Schiffe, Errungenschaften, Kommandanten und Karten
- Bot-Ping und erkannte Spiele

Clan-Stats zeigen Mitglieder, Aktivitaet, Siegrate und aktuelle Liga eines hinterlegten Clans.

Beide Systeme starten auf neuen Servern deaktiviert. Administratoren oder Nutzer mit `Server verwalten` entscheiden ueber Aktivierung und einzelne Anzeigen.

## Notification Center

Acht getrennt steuerbare Module koennen Ereignisse in festgelegte Kanaele posten:

- Schiff des Abends
- neue Logbuch-Beitraege
- neue Clanmitglieder
- Clanaustritte
- Spieler der Woche
- Aufsteiger der Woche
- erstmals im Clan erkanntes Schiff
- neue Clanrekorde

Module, Zielkanaele und verknuepfte Clans werden pro Discord-Server eingestellt. Testposts veraendern den automatischen Zeitplan nicht.

## Demomodus

Der Demomodus zeigt ausgewaehlte echte Bot-Befehle automatisch in einem festen Textkanal. Er unterstuetzt zunaechst 15 Befehle fuer Schiffe, Spieler, Clans, Rankings, Karten und Kommandanten.

Admins bestimmen:

- Zielkanal
- Intervall zwischen zwei und 24 Stunden
- Quelle fuer Spieler und Clans
- jeden einzelnen teilnehmenden Befehl

Die Automatik ist standardmaessig aus und verlangt vor der Aktivierung einen erfolgreichen Test im Zielkanal. Alle aktivierten Befehle kommen einmal an die Reihe, bevor die Reihenfolge neu gemischt wird. Demo-Nachrichten loesen keine Erwaehnungen aus.

## Webplattform

[friendly-helpers.de](https://friendly-helpers.de) ergaenzt den Bot um:

- Spieler-, Clan-, Schiffs-, Karten- und Kommandantenprofile
- Rankings und Meta-Tabellen
- Spieler-, Schiffs- und Clanvergleiche
- teilbare Kurzlinks
- ein dateibasiertes Projekt-Logbuch mit RSS
- einen vollstaendigen Befehlskatalog

Bot und Webseite verwenden dieselbe zentrale PostgreSQL-Datenbasis und dieselben Auswertungsregeln. Dadurch bleiben Links, Kennzahlen und Datenabdeckung zwischen beiden Oberflaechen konsistent.

## Mehrserver-Betrieb

Konfigurationen sind pro Discord-Server getrennt. Automatische Funktionen beginnen in einem sicheren, deaktivierten Ausgangszustand und werden bewusst durch die jeweilige Server-Administration freigeschaltet.
