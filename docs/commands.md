# Commands

Friendly-Helper stellt aktuell 36 globale Slash-Command-Gruppen bereit. Diese Datei beschreibt den oeffentlichen Funktionsumfang; die jeweils aktuellen Optionen und Autocomplete-Vorschlaege zeigt Discord direkt beim Aufruf.

- Webkatalog: [friendly-helpers.de/#bot-befehle](https://friendly-helpers.de/#bot-befehle)
- Bot einladen: [Discord-Invite](https://discord.com/oauth2/authorize?client_id=1385677746847486157&permissions=2952915984&integration_type=0&scope=bot+applications.commands)

## Schiffe und Schiffsdaten

| Command | Beschreibung |
| --- | --- |
| `/info <Schiff>` | Zeigt kompakte Schiffsdaten mit Bild, Bewaffnung, Verbrauchsmaterialien und Link zur Detailseite |
| `/liste [Nation] [Klasse]` | Listet Schiffe, optional nach Nation und Klasse gefiltert |
| `/vergleich <Schiff1> <Schiff2>` | Vergleicht zwei Schiffe anhand technischer Werte und verlinkt die Webauswertung |
| `/zufallsschiff` | Waehlt ein zufaelliges Schiff aus |
| `/schiffstats <Spieler> <Schiff>` | Zeigt die Statistik eines Spielers auf einem konkreten Schiff |
| `/schiffduell <Spieler1> <Spieler2> <Schiff>` | Vergleicht dasselbe Schiff und denselben Modus zwischen zwei Spielern |
| `/schiffs-meta [Filter]` | Zeigt die serverweite Schiffs-Meta, optional nach Tier, Nation, Klasse oder Sortierung gefiltert |

## Spieler

| Command | Beschreibung |
| --- | --- |
| `/mystats <Spieler> <Modus>` | Zeigt Spielerstatistiken fuer PvP, PvE, Solo und Divisionen |
| `/profil <Spieler>` | Buendelt PvP, Ratings, Ranked, meistgespieltes Schiff und aktuelle Form in einem Profil |
| `/ranked <Spieler> <Auswahl>` | Zeigt den aktuellen oder historisch hoechsten Ranked-Rang |
| `/spielerduell <Spieler1> <Spieler2> <Modus>` | Vergleicht zwei Spieler im gewaehlten Statistikmodus |
| `/top_schaden <Spieler>` | Zeigt die zehn Schiffe mit dem hoechsten erfassten Einzelschaden |
| `/hits liste <Spieler> [Filter]` | Zeigt Trefferquoten und erweiterte Schiffswerte als Liste |
| `/meineschiffe <Spieler> [Nation]` | Listet gespielte Schiffe inklusive letztem Gefecht |
| `/rekorde <Spieler>` | Zeigt persoenliche Spielerrekorde |
| `/errungenschaften <Spieler>` | Zeigt unterschiedliche und insgesamt erhaltene Errungenschaften |
| `/expert player <Klasse> <Spieler>` | Zeigt E-, Klasse-1-, Klasse-2- oder Klasse-3-Abzeichen eines Spielers |

## Clans

| Command | Beschreibung |
| --- | --- |
| `/clanmitglieder <Clan>` | Zeigt Clanmitglieder mit Rolle und letztem Gefecht |
| `/clanduell <Clan1> <Clan2>` | Vergleicht zwei Clans fair nach Aktivitaet, typischen Werten und Datenabdeckung |
| `/leaderboard <Clan> <Sortierung> [Min. Gefechte]` | Erstellt ein internes Top-10-Clanranking |
| `/clanrang <Clan> <Spieler> [Min. Gefechte]` | Zeigt die Position eines Spielers innerhalb eines Clans |
| `/clanrekorde <Clan>` | Zeigt Rekorde der aktuellen Clanmitglieder |
| `/clanwars` | Zeigt die Top 5 des EU-Clan-Wars-Leaderboards |
| `/clan-rankings` | Zeigt die Top 5 der Clan-Rangliste |

## Spieler-Rankings

| Command | Beschreibung |
| --- | --- |
| `/spieler-rankings` | Zeigt einen kompakten Ausschnitt der Spieler-Rangliste und verlinkt die vollstaendige Webseite |

## Karten und Kommandanten

| Command | Beschreibung |
| --- | --- |
| `/karte <Karte>` | Zeigt Details zu einer bestimmten Karte |
| `/karten` | Listet vorhandene Karten |
| `/kommandant <Name>` | Zeigt Details zu einem bestimmten Kommandanten |
| `/kommandanten <Nation>` | Listet Kommandanten einer Nation |

## Server-Stats

| Command | Beschreibung |
| --- | --- |
| `/serverstats status` | Zeigt die aktuelle Konfiguration |
| `/serverstats aktivieren` | Aktiviert die zuvor konfigurierte Server-Stats-Anzeige |
| `/serverstats deaktivieren` | Stoppt die Anzeige und raeumt verwaltete Kanaele auf |
| `/serverstats feature` | Schaltet einzelne Statistik-Kanaele an oder aus |
| `/serverstats kategorie` | Waehlt oder erstellt die Zielkategorie |

## Clan-Verknuepfung und Clan-Stats

| Command | Beschreibung |
| --- | --- |
| `/clanserver hinzufügen` | Verknuepft einen WoWS-Clan mit dem Discord-Server |
| `/clanserver status` | Zeigt hinterlegte Clans |
| `/clanserver aktualisieren` | Aktualisiert eine vorhandene Verknuepfung |
| `/clanserver entfernen` | Entfernt eine Clan-Verknuepfung |
| `/clanserverstats status` | Zeigt Konfiguration und aktive Clan-Stats |
| `/clanserverstats aktivieren` | Aktiviert die Clan-Stats-Anzeige |
| `/clanserverstats deaktivieren` | Stoppt die Clan-Stats-Anzeige |
| `/clanserverstats feature` | Schaltet Mitglieder, Aktivitaet, Siegrate oder Liga einzeln |

## Notification Center

| Command | Beschreibung |
| --- | --- |
| `/notifications setup [erstellen]` | Prueft Notification-Kanaele oder erstellt den Standardbereich |
| `/notifications kategorie <Name>` | Setzt den Namen der automatisch verwalteten Kategorie |
| `/notifications kanal <Modul> <Kanal>` | Setzt den Zielkanal eines Moduls |
| `/notifications an <Modul>` | Aktiviert ein einzelnes Modul |
| `/notifications aus <Modul>` | Deaktiviert ein einzelnes Modul |
| `/notifications clan-hinzufuegen <Clan>` | Verknuepft einen Clan fuer Notification-Module |
| `/notifications clan-entfernen <Clan>` | Entfernt eine Notification-Clan-Verknuepfung |
| `/notifications status` | Zeigt die Konfiguration |
| `/notifications liste` | Listet alle acht Module und ihren Zustand |
| `/notifications clans` | Zeigt verknuepfte Clans |
| `/notifications test <Modul>` | Sendet genau einen Beispielpost, ohne den automatischen Zeitplan zu veraendern |

## Demomodus

| Command | Beschreibung |
| --- | --- |
| `/demomodus status` | Zeigt Kanal, Intervall, Quellen, Befehle und letzten Lauf |
| `/demomodus kanal <Kanal>` | Setzt den Zielkanal und verwirft eine alte Testfreigabe |
| `/demomodus quelle <Bereich> <Quelle>` | Waehlt Spieler- oder Clanquelle getrennt aus |
| `/demomodus intervall <Zeit>` | Waehlt zwei, vier, sechs, zwoelf oder 24 Stunden |
| `/demomodus feature <Befehl> <an/aus>` | Schaltet einen der 15 Demo-Befehle |
| `/demomodus test <Befehl> [Kanal]` | Sendet einen einzelnen sicheren Testpost |
| `/demomodus aktivieren` | Startet die Automatik nach erfolgreichem Test im Zielkanal |
| `/demomodus deaktivieren` | Stoppt neue automatische Demo-Posts |

Der Demomodus verwendet echte Command-Ausgaben und passende Datenkombinationen. Demo-Nachrichten loesen keine Erwaehnungen aus. Bei der oeffentlichen Zufallsauswahl werden nur kuerzlich aktive und frisch synchronisierte Spieler verwendet.

## Allgemein

| Command | Beschreibung |
| --- | --- |
| `/help` | Zeigt Befehle, Admin-Systeme und kurze Beispiele direkt in Discord |
| `/aboutme` | Stellt Friendly-Helper und die wichtigsten Projektlinks vor |

## Berechtigungen

Normale Datenbefehle stehen Servermitgliedern zur Verfuegung. Einstellungen fuer Server-Stats, Clan-Stats, Notifications und Demomodus sind nur fuer Administratoren oder Nutzer mit der Discord-Berechtigung `Server verwalten` zugaenglich.

## Weblinks

Viele Commands fuehren direkt zu passenden Spieler-, Clan-, Schiffs-, Ranked- oder Vergleichsseiten. So bleibt Discord kompakt, waehrend ausfuehrliche Daten unter [friendly-helpers.de](https://friendly-helpers.de) verfuegbar sind.
