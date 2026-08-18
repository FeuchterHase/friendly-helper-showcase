<p align="center">
  <img src="assets/friendly-helper-logo.png" width="260" alt="Friendly-Helpers Hasenanker-Logo">
</p>

<h1 align="center">Friendly-Helper Discord-Bot</h1>

<p align="center">
  Ein deutschsprachiger World-of-Warships-Bot fuer Spieler, Clans und Communitys.<br>
  Schnelle Antworten in Discord, ausfuehrliche Auswertungen auf der Webseite.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-aktive%20Entwicklung-c5a059" alt="Status: aktive Entwicklung">
  <img src="https://img.shields.io/badge/Slash--Commands-36-5865F2" alt="36 Slash-Commands">
  <img src="https://img.shields.io/badge/Notification--Module-8-1f6feb" alt="8 Notification-Module">
  <img src="https://img.shields.io/badge/Datenbasis-PostgreSQL-336791" alt="PostgreSQL-Datenbasis">
  <img src="https://img.shields.io/badge/Spiel-World%20of%20Warships-0b7285" alt="World of Warships">
</p>

> Dieses Repository ist die oeffentliche Projektvorstellung. Produktiver Quellcode, interne Infrastruktur, Zugangsdaten, Datenbanken und Betriebslogs sind bewusst nicht enthalten.

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1385677746847486157&permissions=2952915984&integration_type=0&scope=bot+applications.commands"><strong>Bot einladen</strong></a>
  &nbsp;|&nbsp;
  <a href="https://friendly-helpers.de/#bot-befehle"><strong>Befehlskatalog</strong></a>
  &nbsp;|&nbsp;
  <a href="https://friendly-helpers.de"><strong>Webplattform</strong></a>
  &nbsp;|&nbsp;
  <a href="https://discord.gg/AEFeDbAEwt"><strong>Community-Discord</strong></a>
</p>

## Stand August 2026

Friendly-Helper verbindet inzwischen sechs Bereiche zu einem gemeinsamen Werkzeug:

| Bereich | Aktueller Umfang |
| --- | --- |
| Discord-Bot | 36 globale Slash-Commands fuer Schiffe, Spieler, Clans, Rankings und Administration |
| Spieler | Kompaktprofil, neun Statistikmodi, Rekorde, Errungenschaften, Ranked und Schiffsauswertungen |
| Clans | Mitglieder, interne Ranglisten, Clanrekorde, Clan-Wars-Daten und fairer direkter Clanduell-Vergleich |
| Automatisierung | Server-Stats, Clan-Stats, acht Notification-Module und ein konfigurierbarer Demomodus |
| Webseite | Detailprofile, Ranglisten, Vergleiche, Schiffs-Meta, Logbuch, Sitemaps und teilbare Ergebnisse |
| Datenbasis | Gemeinsame PostgreSQL-Datenhaltung fuer Bot, Webseite und Hintergrundaktualisierungen |

## Was Friendly-Helper besonders macht

### Discord bleibt kompakt

Die wichtigsten Werte erscheinen direkt als Embed. Buttons und verlinkte Titel fuehren von dort gezielt zu den passenden Profilen, Rankings oder Vergleichen auf [friendly-helpers.de](https://friendly-helpers.de).

Beispiele:

- `/profil` zeigt PvP-Werte, Ratings, Ranked, meistgespieltes Schiff und aktuelle Form.
- `/schiffstats` und `/schiffduell` greifen auf neun gespeicherte PvP-, PvE- und Clanmodi zu.
- `/clanduell` vergleicht Aktivitaet, typische Mitgliederwerte und Datenabdeckung ohne kuenstlichen Gesamtsieger.
- `/ranked` zeigt aktuellen oder historisch hoechsten Rang mit direktem Link zur Webauswertung.

### Automatik bleibt unter Admin-Kontrolle

Server-Stats, Clan-Stats, Notifications und Demomodus starten auf neuen Servern nicht ungefragt. Administratoren oder Nutzer mit `Server verwalten` bestimmen Kanal, Umfang und Aktivierung.

Der Demomodus kann 15 ausgewaehlte echte Bot-Befehle in einem festen Kanal zeigen. Vor der Aktivierung ist ein erfolgreicher Test Pflicht; Nachrichten loesen keine Erwaehnungen aus.

### Bot und Webseite nutzen dieselbe Grundlage

Discord ist der schnelle Einstieg. Die Webseite ergaenzt ausfuehrliche Tabellen, Diagramme, Ranglisten und teilbare Vergleiche. Beide Oberflaechen verwenden dieselbe zentrale Datenbasis und dieselben fachlichen Regeln.

## Produktansichten

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="screenshots/player-profile.webp" alt="Kompaktes Friendly-Helper Spielerprofil in Discord"><br>
      <strong>Spielerprofil</strong><br>
      PvP, Ratings, Ranked, meistgespieltes Schiff, Form und direkte Profilwege.
    </td>
    <td width="50%" valign="top">
      <img src="screenshots/clan-duel.webp" alt="Friendly-Helper Clanduell in Discord"><br>
      <strong>Clanduell</strong><br>
      Aktivitaet und typische Mitgliederwerte mit transparenter Datenabdeckung.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="screenshots/demo-mode-status.webp" alt="Status des Friendly-Helper Demomodus"><br>
      <strong>Demomodus</strong><br>
      Kanal, Intervall, Quellen und 15 einzeln schaltbare Beispielbefehle.
    </td>
    <td width="50%" valign="top">
      <img src="screenshots/notifier-new-ship.png" alt="Friendly-Helper meldet ein neues Schiff im Clan"><br>
      <strong>Notification Center</strong><br>
      Clanereignisse werden nur bei einer tatsaechlich erkannten Aenderung gepostet.
    </td>
  </tr>
</table>

## Beispielhafte Commands

| Command | Zweck |
| --- | --- |
| `/profil <Spieler>` | Kompaktes Spielerprofil mit direkten Links zu vier Detailbereichen |
| `/vergleich <Schiff1> <Schiff2>` | Technischer Schiffsvergleich mit ausfuehrlicher Webansicht |
| `/schiffduell <Spieler1> <Spieler2> <Schiff>` | Dasselbe Schiff und derselbe Modus fuer zwei Spieler |
| `/clanduell <Clan1> <Clan2>` | Fairer Clanvergleich ohne rohe Summenwertung |
| `/ranked <Spieler> <Auswahl>` | Aktueller oder historisch hoechster Ranked-Rang |
| `/notifications ...` | Acht getrennt steuerbare automatische Meldungen |
| `/demomodus ...` | Admin-gesteuerte, wechselnde Beispiele echter Bot-Befehle |

Die vollstaendige Liste aller 36 Commands steht in [docs/commands.md](docs/commands.md) und auf der [Webseite](https://friendly-helpers.de/#bot-befehle).

## Datenschutz und Projektgrenze

Dieses Showcase enthaelt ausschliesslich oeffentliche Produktdokumentation und ausgewaehlte Beispielbilder. Es enthaelt insbesondere keine Tokens, API-Keys, Datenbank-Dumps, Logs, produktive Serverkonfiguration oder private Codebasis.

Private oder nicht verfuegbare WoWS-Profile werden gesondert behandelt und nicht als Nullwerte ausgegeben. Automatische Discord-Funktionen werden pro Server bewusst konfiguriert.

Mehr dazu: [docs/privacy.md](docs/privacy.md)

## Dokumentation

- [Features](docs/features.md)
- [Alle Commands](docs/commands.md)
- [Datenschutz und Transparenz](docs/privacy.md)
- [Roadmap](docs/roadmap.md)
- [Showcase-Changelog](docs/changelog.md)

## Links

- Webseite: [friendly-helpers.de](https://friendly-helpers.de)
- Bot einladen: [Discord-Invite](https://discord.com/oauth2/authorize?client_id=1385677746847486157&permissions=2952915984&integration_type=0&scope=bot+applications.commands)
- Community: [discord.gg/AEFeDbAEwt](https://discord.gg/AEFeDbAEwt)
- Befehlskatalog: [friendly-helpers.de/#bot-befehle](https://friendly-helpers.de/#bot-befehle)
- Logbuch: [friendly-helpers.de/blog](https://friendly-helpers.de/blog)
