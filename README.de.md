<p align="center">
  <img src="assets/friendly-helper-logo.png" width="240" alt="Friendly Helpers Logo mit Hase und Anker">
</p>

# Friendly Helpers

[English](README.md) · **Deutsch**

Friendly Helpers ist unser unabhängiges Communityprojekt: eine öffentliche Webseite, der Discord-Bot **Friendly-Helper**, Spieler- und Clanstatistiken, Spielinformationen zu World of Warships, redaktionelle Artikel und konfigurierbare Communityfunktionen. YouTube-Benachrichtigungen, Begrüßungen und andere Serverwerkzeuge eignen sich auch für Communitys ohne Bezug zu World of Warships. Discord liefert schnelle Antworten; die Webseite ergänzt ausführliche Profile, Vergleiche und Erklärungen.

**YouTube-Ergänzung: 5. Dezember 2026.** Webseite, Discord-Bot und Control Panel sind auf Deutsch und Englisch verfügbar. Die englische Botfassung ist produktiv aktiviert; die persönliche Discord-Abnahme wurde vom Projektinhaber abgeschlossen und bestätigt. Siehe die [Sprachübersicht](docs/languages.de.md).

> Dieses Repository enthält ausschließlich öffentliche Dokumentation und Präsentationsmaterial. Sämtliche Entwicklungsquellen bleiben privat. Programmcode, ausführbare Beispiele, interne Konfigurationen und Implementierungsdokumentation gehören nicht hierher. Dieses Repository stellt kein Paket zum Selbstbetrieb bereit.

[English website](https://friendly-helpers.de/en/) · [Deutsche Webseite](https://friendly-helpers.de/) · [Bot einladen](https://friendly-helpers.de/bot/invite) · [Community-Discord](https://discord.gg/AEFeDbAEwt) · [Control Panel](https://cp.friendly-helpers.de/) · [Dienststatus](https://friendly-helpers.de/status)

## Was unser Projekt bietet

| Bereich | Öffentlich verfügbare Funktionen |
| --- | --- |
| Discord | Deutsche und englische Antworten, Schiffsinformationen, Spieler- und Clanprofile, Ranglisten, Vergleiche, Karten, Kommandanten und passende Hilfen mit Links zu ausführlichen Webansichten |
| Statistiken | Spielerrekorde, Errungenschaften, Schiffsstatistiken, Clanaktivität und Vergleiche; PvP, Co-op, Unternehmen, Clangefechte und kumulierte Ranked-Daten, soweit unterstützt |
| Spieldaten | Schiffsprofile und Forschungsinformationen, Kommandanten, Karten, Schiffsvergleiche und filterbare Tabellen |
| [Schiffsklone](https://friendly-helpers.de/ship-clones) | Originale und ihre geklonten Versionen nebeneinander, mit Suche, Klassenfiltern, Schiffslinks und Meta-Rängen; `/klone` findet dieselbe Schiffsfamilie in Discord |
| Clan Center | Bekannte EU-Clans entdecken, ihre Profile filtern und Clans in Explorer- und Match-Ansichten vergleichen |
| FH Mods | Vier alternative WoWS-Ribbon-Designs mit Vorschauen, direkten Downloads und Installationshilfen |
| Communityfunktionen | Server- und Clanstatistiken, Willkommensnachrichten, konfigurierbare Benachrichtigungen, Demomodus und Quizfunktionen |
| [YouTube-Benachrichtigungen](https://friendly-helpers.de/bot/youtube) | Neue Videos ausgewählter YouTube-Kanäle in festgelegten Discord-Kanälen; für jeden Server verfügbar und bis zur Einrichtung und Aktivierung deaktiviert |
| Verwaltung | Deutsches und englisches Control Panel mit Discord-Anmeldung für die berechtigte Serververwaltung; persönliche Oberflächensprache und Bot-Sprache des Servers sind getrennte Einstellungen |
| PatchRadar | Veröffentlichte Spielversionsvergleiche, Schiffsänderungen, Vergleichshistorie und optionale Discord-Benachrichtigungen |
| Logbuch | Nachrichten, Anleitungen und Projektartikel, Kategorien, Autorenseiten, RSS und gesondert freigegebene englische Übersetzungen |
| Websprachen | Deutsche und englische Navigation, Datenseiten, Bot Center, Logbuch und PatchRadar sowie sprachbezogene Links, gespeicherte Präferenzen und Hell-/Dunkelansicht |

Das **Operations Center** wird auf ausgewählten, dafür aktivierten Servern begrenzt zur Organisation interner Spieltermine eingeführt. Es ist nicht allgemein für jeden Server freigegeben. Siehe die [Verfügbarkeitsübersicht](docs/roadmap.de.md).

## Statistiken richtig einordnen

Wir verbinden WoWS-Informationen mit regelmäßig aktualisierten Spieler- und Clandaten. Abdeckung und Aktualität hängen von der Quelle und dem gewählten Modus ab. Kumulierte Ranked-Statistiken und saisonaler Ranked-Fortschritt beantworten unterschiedliche Fragen. Für Unternehmen stehen nicht alle PvP-Kennzahlen zur Verfügung. Private, fehlende oder unvollständige Daten müssen als solche gelesen werden und nicht als schlechte Leistung.

FH-Bewertungen sind unsere eigene Auswertung und keine offizielle Wargaming-Bewertung. Ranglisten und Vergleiche zeigen ihre Datengrundlage und die jeweiligen Grenzen. Die [Funktionsübersicht](docs/features.de.md) erklärt diese Unterschiede.

## Erste Schritte

Die Webseite lässt sich ohne Installation nutzen. Das [Bot Center](https://friendly-helpers.de/bot-labor) erklärt Bot und Einrichtung. Über die [Einladungsseite](https://friendly-helpers.de/bot/invite) fügt man den Bot einem Discord-Server hinzu, den man verwalten darf, öffnet `/help` und richtet die gewünschten Funktionen und Zielkanäle ein.

Neue Server starten auf Deutsch. Serverinhaber und Mitglieder mit **Server verwalten** können die öffentlichen Botantworten über `/speak` oder das Control Panel auf Englisch umstellen. Befehlsnamen richten sich nach der persönlichen Discord-Sprache: `/meineschiffe` erscheint in englischem Discord als `/myships`, unabhängig von der Antwortsprache des Servers. Die [Nutzungsanleitung](docs/usage.de.md) erklärt die Einrichtung; die [Befehlsübersicht](docs/commands.de.md) führt beide Namensfassungen auf.

Die öffentlichen Funktionen sind kostenlos. Friendly Helpers ist ein unabhängiges Communityprojekt und nicht mit Wargaming oder Discord verbunden. Deren Marken und Spielmaterialien gehören den jeweiligen Rechteinhabern. Siehe die [Nutzungsbedingungen](https://friendly-helpers.de/nutzungsbedingungen).

## Produktbeispiele

**YouTube-Benachrichtigungen:** Öffne `/youtube` in Discord oder den YouTube-Bereich im [Control Panel](https://cp.friendly-helpers.de/). Füge Kanäle hinzu, wähle Ziele und aktiviere nur die Benachrichtigungen, die deine Community möchte. Eine YouTube-Anmeldung, ein eigener API-Schlüssel oder ein zusätzlicher Discord-Bot sind nicht erforderlich. Siehe die [Funktionsbeschreibung](docs/features.de.md#youtube-benachrichtigungen) und die [Einrichtungsschritte](docs/usage.de.md#youtube-benachrichtigungen).

Diese echten deutschen Discord-Screenshots stammen vom **5. Dezember 2026**. Die Einstellungen zeigen die Ersteinrichtung vor der ausdrücklichen Aktivierung: Das Modul ist inaktiv, kein Zielkanal ausgewählt und die Veröffentlichung des letzten Videos ausgeschaltet. Die Ankündigung zeigt beispielhaft ein bereits verfügbares Video.

| YouTube-Einstellungen in Discord | Veröffentlichte YouTube-Ankündigung |
| --- | --- |
| ![Private deutsche YouTube-Einstellungen mit inaktivem Modul, ohne Standardzielkanal und mit ausgeschalteter Option für das letzte Video](screenshots/youtube-discord-settings.png) | ![Friendly-Helper-Ankündigung eines bereits vorhandenen Friendly-Helpers-YouTube-Videos mit Titel, Link und YouTube-Vorschau](screenshots/youtube-notification.png) |

**Find my clone · 1. Dezember 2026:** Diese aktuellen deutschen Bot-Antworten zeigen beide Suchrichtungen: vom Original zu seinen Varianten und vom Klon zurück zum Original.

| Original → Varianten | Klon → Original |
| --- | --- |
| ![Deutsche Bot-Antwort für Kongō mit Original und fünf Varianten](screenshots/ship-clones-kongo.webp) | ![Deutsche Bot-Antwort für Hornet B mit Hornet, AL Hornet und Hornet B](screenshots/ship-clones-hornet-b.webp) |

Die folgenden älteren Screenshots zeigen **deutsche Discord-Ansichten vom August 2026**. Sie veranschaulichen die Nutzung; Werte und Gestaltung sind historische Beispiele. Die aktuelle englische Oberfläche ist darauf nicht zu sehen.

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
