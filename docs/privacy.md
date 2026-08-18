# Datenschutz und Transparenz

Dieses oeffentliche Showcase-Repository beschreibt den Funktionsumfang von Friendly-Helper. Es ist bewusst von der produktiven Codebasis und dem laufenden Server getrennt.

## Was dieses Repository enthaelt

- oeffentliche Produktdokumentation
- eine Uebersicht der Slash-Commands
- ausgewaehlte Beispielbilder aus Bot-Ausgaben
- eine grobe, nicht interne Roadmap
- das oeffentliche Showcase-Changelog

## Was nicht enthalten ist

- Bot-Tokens oder API-Keys
- Passwoerter oder Umgebungsdateien
- Datenbank-Dumps
- Logs oder Discord-Nutzungsprotokolle
- produktive Serverkonfiguration
- interne Pfade und Betriebsanweisungen
- Crawler-, Watchdog- oder Collector-Implementierungen
- private Python-, JavaScript- oder Shell-Codebasis

Das Repository dient der transparenten Projektvorstellung, nicht der Offenlegung des Produktionssystems.

## Verarbeitete Produktdaten

Friendly-Helper arbeitet mit oeffentlich beziehungsweise ueber die World-of-Warships-API verfuegbaren Spieldaten und mit Discord-Serverinformationen, soweit diese fuer eine aktivierte Funktion erforderlich sind.

Beispiele:

- Spieler-, Schiffs- und Ranked-Daten
- Claninformationen und aktuelle Clanmitgliedschaften
- Ranglisten- und Vergleichswerte
- Discord-Mitgliederzahlen oder Online-Status fuer aktivierte Server-Stats
- pro Server konfigurierte Zielkanaele und Funktionsschalter

Bot und Webplattform verwenden eine gemeinsame PostgreSQL-Datenbasis. Dieses Showcase enthaelt daraus weder Datenexporte noch Datenbankdateien.

## Private oder fehlende WoWS-Profile

Ist ein Profil im Spiel privat oder sind Werte nicht verfuegbar, wird dieser Zustand gesondert behandelt. Fehlende Daten sollen nicht als Null oder als schlechte Leistung erscheinen.

Auch Vergleiche weisen ihre Datenabdeckung aus. Nicht auswertbare Spieler werden nicht heimlich in Leistungswerte eingerechnet.

## Admin-gesteuerte Automatik

Server-Stats, Clan-Stats, Notifications und Demomodus starten auf neuen Discord-Servern deaktiviert. Nur Administratoren oder Nutzer mit `Server verwalten` koennen diese Systeme einstellen.

Der Demomodus verlangt vor der Aktivierung einen erfolgreichen Test im gewaehlten Kanal. Seine Nachrichten unterdruecken Erwaehnungen. Bei der zufaelligen Web-Auswahl werden ausschliesslich geeignete oeffentliche Spieler- und Clan-Eintraege verwendet.

## Beispielbilder

Die Screenshots in diesem Repository zeigen reale Produktansichten mit oeffentlich einsehbaren WoWS-Spieler- oder Claninformationen. Sie enthalten keine Bot-Tokens, internen Logs, Datenbankzugriffe oder privaten Serverpfade.

## Projektgrenze

Die produktive Codebasis bleibt privat. Sicherheitsrelevante Details und Betriebsdaten werden nicht in das oeffentliche Showcase kopiert. Der oeffentliche Befehlskatalog und die sichtbaren Funktionen koennen jederzeit unter [friendly-helpers.de](https://friendly-helpers.de) geprueft werden.
