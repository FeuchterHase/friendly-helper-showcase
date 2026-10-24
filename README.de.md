<p align="center">
  <img src="assets/friendly-helper-logo.png" width="240" alt="Friendly Helpers Logo mit Hase und Anker">
</p>

# Friendly Helpers

[English](README.md) · **Deutsch**

Friendly Helpers ist unser unabhängiges Communityprojekt rund um World of Warships: eine öffentliche Webseite, der Discord-Bot **Friendly-Helper**, Spieler- und Clanstatistiken, Spielinformationen, redaktionelle Artikel und konfigurierbare Communityfunktionen. Discord liefert schnelle Antworten; die Webseite ergänzt ausführliche Profile, Vergleiche und Erklärungen.

**Dokumentationsstand: 24. Oktober 2026.** Die Webseite ist auf Deutsch und Englisch verfügbar. Discord-Bot und Control Panel sind derzeit deutschsprachig.

> Dieses Repository enthält ausschließlich öffentliche Dokumentation und Präsentationsmaterial. Sämtliche Entwicklungsquellen bleiben privat. Programmcode, ausführbare Beispiele, interne Konfigurationen und Implementierungsdokumentation gehören nicht hierher. Dieses Repository stellt kein Paket zum Selbstbetrieb bereit.

[English website](https://friendly-helpers.de/en/) · [Deutsche Webseite](https://friendly-helpers.de/) · [Bot einladen](https://discord.com/oauth2/authorize?client_id=1385677746847486157&permissions=2952915984&integration_type=0&scope=bot+applications.commands) · [Community-Discord](https://discord.gg/AEFeDbAEwt) · [Control Panel](https://cp.friendly-helpers.de/) · [Dienststatus](https://friendly-helpers.de/status)

## Was unser Projekt bietet

| Bereich | Öffentlich verfügbare Funktionen |
| --- | --- |
| Discord | Schiffsinformationen, Spieler- und Clanprofile, Ranglisten, Vergleiche, Karten, Kommandanten und passende Hilfen mit Links zu ausführlichen Webansichten |
| Statistiken | Spielerrekorde, Errungenschaften, Schiffsstatistiken, Clanaktivität und Vergleiche; PvP, Co-op, Unternehmen, Clangefechte und kumulierte Ranked-Daten, soweit unterstützt |
| Spieldaten | Schiffsprofile und Forschungsinformationen, Kommandanten, Karten, Schiffsvergleiche und filterbare Tabellen |
| Communityfunktionen | Server- und Clanstatistiken, Willkommensnachrichten, konfigurierbare Benachrichtigungen, Demomodus und Quizfunktionen |
| Verwaltung | Discord-Anmeldung am Control Panel, über das berechtigte Administratoren unterstützte Funktionen ihrer eigenen Server verwalten |
| PatchRadar | Veröffentlichte Spielversionsvergleiche, Schiffsänderungen, Vergleichshistorie und optionale Discord-Benachrichtigungen |
| Logbuch | Nachrichten, Anleitungen und Projektartikel, Kategorien, Autorenseiten, RSS und gesondert freigegebene englische Übersetzungen |
| Websprachen | Deutsche und englische Navigation, Datenseiten, Hilfeseiten, Logbuch und PatchRadar sowie sprachbezogene Links und Suchmaschinenauffindbarkeit |

Das **Operations Center** wird begrenzt zur Organisation interner Spieltermine eingeführt auf ausgewählten, dafür aktivierten Servern. Es ist nicht allgemein für jeden Server freigegeben. Siehe die [Verfügbarkeitsübersicht](docs/roadmap.de.md).

## Statistiken richtig einordnen

Wir verbinden WoWS-Informationen mit regelmäßig aktualisierten Spieler- und Clandaten. Abdeckung und Aktualität hängen von der Quelle und dem gewählten Modus ab. Kumulierte Ranked-Statistiken und saisonaler Ranked-Fortschritt beantworten unterschiedliche Fragen. Für Unternehmen stehen nicht alle PvP-Kennzahlen zur Verfügung. Private, fehlende oder unvollständige Daten müssen als solche gelesen werden und nicht als schlechte Leistung.

FH-Bewertungen sind unsere eigene Auswertung und keine offizielle Wargaming-Bewertung. Ranglisten und Vergleiche zeigen ihre Datengrundlage und die jeweiligen Grenzen. Die [Funktionsübersicht](docs/features.de.md) erklärt diese Unterschiede.

## Erste Schritte

Die Webseite lässt sich ohne Installation nutzen. Für den Bot fügt man ihn einem Discord-Server hinzu, den man verwalten darf, öffnet `/help` und richtet die gewünschten Funktionen und Zielkanäle ein. Die Verfügbarkeit hängt von Servereinstellungen und Berechtigungen ab. Die [Nutzungsanleitung](docs/usage.de.md) erklärt den Einstieg; die [Befehlsübersicht](docs/commands.de.md) beschreibt die öffentlichen Commands.

Die öffentlichen Funktionen sind kostenlos. Friendly Helpers ist ein unabhängiges Communityprojekt und nicht mit Wargaming oder Discord verbunden. Deren Marken und Spielmaterialien gehören den jeweiligen Rechteinhabern. Siehe die [Nutzungsbedingungen](https://friendly-helpers.de/nutzungsbedingungen).

## Produktbeispiele

Die vorhandenen Screenshots zeigen **deutsche Discord-Ansichten vom August 2026**. Sie veranschaulichen die Nutzung; Werte und Gestaltung sind historische Beispiele und weder aktuelle Statistiken noch eine englische Botoberfläche.

| Spielerprofil | Clanvergleich |
| --- | --- |
| ![Deutsches Discord-Spielerprofil mit Links zu Webdetails](screenshots/player-profile.webp) | ![Deutscher Discord-Clanvergleich mit Aktivität und Datenabdeckung](screenshots/clan-duel.webp) |

Weitere historische Beispiele: [Demomodus-Einstellungen](screenshots/demo-mode-status.webp) und [Benachrichtigung über ein neu erkanntes Schiff im Clan](screenshots/notifier-new-ship.png).

## Dokumentation

Jede Anleitung besitzt eine vollständige englische Fassung, die oben verlinkt ist.

| Anleitung | Inhalt |
| --- | --- |
| [Funktionen](docs/features.de.md) | Webseite, Bot, Statistiken, Inhalte und Communitywerkzeuge |
| [Befehle](docs/commands.de.md) | Öffentliche Discord-Befehle und Verwaltungsgruppen |
| [Erste Schritte](docs/usage.de.md) | Gehostete Webseite, Boteinladung und Servereinrichtung |
| [Projektüberblick](docs/architecture.de.md) | Zusammenspiel der öffentlichen Teile von Friendly Helpers |
| [Sprachen](docs/languages.de.md) | Deutsche und englische Inhalte, Artikel und Auffindbarkeit |
| [Datenschutz und Veröffentlichungsumfang](docs/privacy.de.md) | Datentransparenz, Kontakt und Repository-Grenzen |
| [Verfügbarkeit und Ausblick](docs/roadmap.de.md) | Veröffentlichte Funktionen, begrenzte Einführung und weitere Arbeit |
| [Änderungsverlauf](docs/changelog.de.md) | Öffentliche Meilensteine und Dokumentationshistorie |

Fragen und Korrekturen sind in unserem [Community-Discord](https://discord.gg/AEFeDbAEwt) willkommen. Für personenbezogene Anliegen gilt der Kontakt in der [Datenschutzerklärung](https://friendly-helpers.de/datenschutz); Kontodetails und vertrauliche Informationen gehören nicht in öffentliche Repository-Diskussionen.
