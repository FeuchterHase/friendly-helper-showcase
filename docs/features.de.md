# Funktionen

[English](features.md) · [Deutsch](features.de.md) · [Projektübersicht](../README.de.md)

Die Übersicht beschreibt die öffentlich nutzbaren Werkzeuge. Für die ersten Schritte hilft die [Einrichtung](usage.de.md).

Friendly Helpers verbindet einen Discord-Bot, eine öffentliche Webseite und ein Control Panel im Browser. Neben World-of-Warships-Informationen bietet das Projekt allgemeine Communitywerkzeuge wie YouTube-Benachrichtigungen und Begrüßungen. Der Bot liefert kompakte Antworten in Discord; die Webseite ergänzt ausführliche Profile, Vergleiche und Nachschlageinformationen. Die Administration entscheidet, welche Community-Funktionen auf ihrem Server genutzt werden.

Die Funktionen stehen auf der [betriebenen Webseite](https://friendly-helpers.de/) bereit; die [Einladungsführung](https://friendly-helpers.de/bot/invite) erklärt den Einstieg mit dem Bot. Dieses Repository dokumentiert den Dienst. Entwicklungsquellen und Bereitstellungsanleitungen bleiben privat.

Webseite, reguläre Control-Panel-Oberfläche und Bot unterstützen Deutsch und Englisch. Die Webseite bietet außerdem ein helles und ein dunkles Farbschema und merkt sich eine bewusst gewählte Sprache oder Darstellung im Browser. Dunkel und Deutsch bleiben die Ausgangswerte. Bot-Sprache, persönliche Discord-Sprache und Control-Panel-Sprache besitzen getrennte Einstellungen; siehe [Sprachübersicht](languages.de.md).

## Spieler und Statistiken

Finde öffentliche Spieler und Clans auf [EU](https://friendly-helpers.de/players) oder [NA](https://friendly-helpers.de/na/players). Profil, gespielte Schiffe und Vergleiche hängen davon ab, welche Daten Wargaming bereitstellt. Spieler- und Clanverzeichnisse, Clan Center und regionale Ranglisten sind EU-Angebote. In Discord ist `/profil` auf EU begrenzt. Auf der Website gibt es auch NA-Profile.

**Leistungsentwicklung im EU-Profil** · Wähle den Gefechtsmodus. Du siehst bei ausreichenden Tagesständen die Veränderung seit Erfassungsbeginn und Zeiträume von 7, 30 oder 90 Tagen. Teilzeiträume werden ausgewiesen, die Uhrzeiten stehen in UTC. Die Erfassung beginnt für jedes Konto mit dem ersten nutzbaren Stand. Frühere Gefechte werden nicht rekonstruiert. Es gibt keine historische FH-/PR-Reihe oder einzelne Schiffsverläufe.

**Bewertung und Datenquellen** · Spieler- und Clanzahlen stammen aus der Wargaming Public API. Die [FH- und PR-Werte](https://friendly-helpers.de/fh-rating) sind eigene Auswertungen. Der FH-Gesamtwert bezieht sich auf PvP-Zufallsgefechte, andere unterstützte Modi haben eigene Werte. Unternehmen und Ranked zeigen keine FH- oder PR-Werte. Die EU-Rangliste nutzt einen geprüften Nachtstand. Auf NA gibt es keine EU-Ersatzwerte oder eigene Leistungshistorie.

In Spielerprofilen, persönlichen Schiffsstatistiken und Schiffsduellen stehen je nach Datenlage bis zu elf Modi zur Verfügung. Beim Spielervergleich entfallen die Clangefechte.

- PvP: gesamt, solo, Zweierdivision und Dreierdivision.
- Co-op: gesamt, solo, Zweierdivision und Dreierdivision.
- Unternehmen, Clangefechte und Ranked gesamt.

Ranked-Gesamtstatistiken umfassen mehrere Saisons. Die gesonderten Ranked-Seiten behalten ihre Saisonauswahl und saisonbezogenen Schiffsergebnisse.

Unternehmen-Vergleiche verwenden verfügbare Kennzahlen wie Siegrate, durchschnittliche EP und Überlebensrate. Die Webseite benennt die Vergleichsstichprobe und ihre Abdeckung. Fehlende Schadenswerte, Ratings oder Rekorde werden nicht erfunden. Unternehmen und Ranked erhalten keine FH- oder PR-Wertung. Der FH-Gesamtwert im Spielerprofil basiert auf PvP-Zufallsgefechten; er ist unsere eigene Orientierungshilfe und kein offizielles Wargaming-Rating.

## Schiffe, Kommandanten und Karten

| Bereich | Verfügbare Informationen |
| --- | --- |
| [Schiffe](https://friendly-helpers.de/ships) | Suche und Filter nach Name, Nation, Klasse und Stufe; Schiffsabbildungen, Beschreibungen, Bewaffnung, Überlebensfähigkeit, Beweglichkeit, Verborgenheit, Verbrauchsmaterialien, Verbesserungen und verfügbare Module. |
| Schiffsdetails | Forschungsverbindungen, Flugzeuge und besondere Waffeneigenschaften, soweit verfügbar, sowie bekannte Spieler und Links zu ihren Schiffstats. |
| [Schiffsklone](https://friendly-helpers.de/ship-clones) | Alphabetische Übersicht von Originalen und ihren geklonten Versionen, mit Suche, Klassen- und Stufenfiltern, Sortierung, Schiffsbildern, Nationalflaggen, Schiffslinks und verlinkten Meta-Rängen. |
| [Kommandanten](https://friendly-helpers.de/kommandanten) | Porträts, Nation, Talente, verbesserte und normale Fertigkeiten sowie Ranglaufbahn. |
| [Karten](https://friendly-helpers.de/karten) | Kartenbilder, Beschreibungen und verfügbare Gefechtsinformationen in beiden Sprachen. |

Passende Schiffs- und Kommandantenseiten verlinken außerdem veröffentlichte Logbuchartikel. Der Bot zeigt kompakte Schiffsinformationen, gefilterte Listen, ein Zufallsschiff, Karten und Kommandanten direkt in Discord.

Die technischen Schiffsdaten stammen aus den Spieldaten von World of Warships. [Schiffe & Technik](https://friendly-helpers.de/bot/tutorials#schiffe) zeigt die Suche, Klone und Vergleiche im Discord-Bot.

**Find my clone:** `/klone schiff:Hornet B` findet das Original Hornet, AL Hornet und Hornet B. Du kannst mit einem Original oder einem Klon beginnen; die Antwort enthält ein Bild, Links zu den Schiffsseiten und einen Button zur vollständigen Liste. Im englischen Discord heißt der Befehl `/clones ship:Hornet B`. Hinweise in der Liste erklären relevante Unterschiede zwischen den Varianten.

## Vergleiche

| Werkzeug | Zweck |
| --- | --- |
| [Schiffsvergleich](https://friendly-helpers.de/vergleich) | Eigenschaften zweier Schiffe gegenüberstellen. |
| [Spielerduell](https://friendly-helpers.de/spielerduell) | Zwei Spieler im selben Gefechtsmodus vergleichen. |
| [Schiffduell](https://friendly-helpers.de/schiffduell) | Zwei Spieler auf demselben Schiff und im selben Modus vergleichen. |
| [Schiffstats](https://friendly-helpers.de/schiffstats) | Die Ergebnisse eines Spielers auf einem Schiff betrachten und mit der verfügbaren Stichprobe im selben Modus vergleichen. |
| [Clanduell](https://friendly-helpers.de/clanduell) | Aktivität, typische Mitgliederleistung, Clangefechtsinformationen und Datenabdeckung gegenüberstellen. |

Clanvergleiche zeigen die einzelnen Kennzahlen getrennt, ohne aus bloßen Summen einen künstlichen Gesamtsieger zu bestimmen. Fehlende oder private Daten bleiben von tatsächlichen Nullwerten unterscheidbar. Passende Discord-Befehle verlinken die ausführlichen Webauswertungen; unterstützte Seiten bieten Links zum Teilen.

## Clans und Ranglisten

Die Clansuche erschließt Clanprofile, Mitgliederlisten, Rollen, Aktivität und Gefechtsverteilungen. Das [Clan Center](https://friendly-helpers.de/clan-center/) ersetzt das frühere alphabetische EU-Clanverzeichnis durch zwei Zugänge zu den bekannten EU-Clans:

- **Clan Explorer:** Clans in Karten- oder Tabellenansicht suchen, filtern und sortieren; Gefechtsmodusverteilung, Datenabdeckung sowie Links zu Profilen und Vergleichen ansehen.
- **Clan Match:** Vorlieben für Gefechtsmodus, Spielstärke, Clangröße, Aktivität und Wettbewerbserfahrung auswählen und anhand der verfügbaren Nachweise passende Clans finden.

Ein Match setzt Nachweise für jede gewählte Vorliebe voraus. Fehlende Daten zählen nicht als schlechtes Ergebnis. Ein Passungswert belegt weder den sozialen Charakter eines Clans noch, dass er gerade Mitglieder sucht. Discord ergänzt Clanranglisten, den persönlichen Rang innerhalb eines Clans und Rekorde der aktuellen Mitglieder.

Die Webseite bietet:

- [Spieler-Rankings](https://friendly-helpers.de/player-rankings) mit Modusauswahl und verfügbaren Leistungswerten.
- [Clan-Rankings](https://friendly-helpers.de/clan-rankings) für bekannte EU-Clans.
- [Clangefechte](https://friendly-helpers.de/clan-wars) mit Ligen, Divisionen, Punkten und Gefechten aus dem EU-Clanportal von World of Warships.
- [Ranked-Schiffe](https://friendly-helpers.de/ranked-schiffe) sowie saisonbezogene Ranked-Schiffsansichten einzelner Spieler.
- [Schiffs-Meta](https://friendly-helpers.de/schiffs-meta) aus bekannten EU-PvP-Ergebnissen, mit Filtern und Angaben zur Stichprobe.
- [Schiffs-Abzeichen](https://friendly-helpers.de/schiffs-abzeichen) für Experten-, Klasse-1-, Klasse-2- und Klasse-3-Abzeichen aus bekannten Spielerprofilen.

Ranglisten beschreiben den verfügbaren Datenbestand. Sie versprechen weder die vollständige Erfassung aller EU-Accounts noch eine sofortige Aktualisierung jedes Werts.

## Patch Radar

Der [Patch Radar](https://friendly-helpers.de/patch-radar) vergleicht veröffentlichte Schiffsdatenstände. Er zeigt geänderte Schiffe, neue Datenkatalogeinträge und entfernte Katalogeinträge, mit Filtern nach Kategorie, Stufe, Nation, Klasse und Schiffsname. Änderungen behalten ihre Vorher-/Nachher-Werte, soweit vorhanden, und werden als Buff, Nerf, gemischte oder sonstige Änderung eingeordnet, sofern die Daten diese Aussage tragen.

Ein neuer Katalogeintrag bedeutet nicht automatisch, dass ein Schiff bereits im Spiel erhältlich ist. Die Webseite bietet den Patch Radar auf Deutsch und Englisch. Der Bot ergänzt `/patchradar` und einstellbare Patch-Radar-Benachrichtigungen in der Bot-Sprache des Servers.

## Friendly Helpers Mods

[FH Mods](https://friendly-helpers.de/mods) bietet FH Clear, FH Modern Military, FH Premium Gaming, FH Naval Heritage und [FH Dazzle](https://friendly-helpers.de/mods/fh-dazzle). Wähle ein Design für die Gefechtsbänder (Ribbons) und installiere nur eine Variante zur selben Zeit.

Die jeweilige Modseite zeigt Vorschauen, Download und Einbauhilfe. Prüfe nach einem Spielupdate die dort genannte Version.

## Logbuch und öffentliche Informationen

Das [Logbuch](https://friendly-helpers.de/blog) behandelt Friendly Helpers, Bot & Discord, World of Warships und Where Winds Meet. Es bietet Artikelsuche, Kategorien, Bilder, verwandte Beiträge und Links zu passenden Schiffen und Kommandanten. Freigegebene englische Übersetzungen stehen neben ihren deutschen Originalen bereit. Neue Übersetzungen benötigen eine eigene Freigabe; künftige Artikel werden nicht automatisch in beiden Sprachen zugesagt.

Neuigkeiten zum Projekt erscheinen in der Kategorie [Friendly-Helpers](https://friendly-helpers.de/blog/kategorie/friendly-helpers).

Der [deutsche RSS-Feed](https://friendly-helpers.de/blog/feed.xml) ermöglicht das Abonnieren neuer Beiträge. Automatische Logbuchmeldungen folgen der Bot-Sprache des Servers: Englische Server erhalten die freigegebene englische Artikelfassung, soweit verfügbar, andernfalls das deutsche Original mit einem deutlichen Sprachhinweis. Eine später freigegebene Übersetzung löst keine zweite Ankündigung desselben Artikels aus. Where-Winds-Meet-Ankündigungen und Diskussionsbuttons zu Artikeln sind auf die Friendly-Helpers-Hauptcommunity begrenzt.

[Wiki](https://friendly-helpers.de/wiki), [FH-Rating-Erklärung](https://friendly-helpers.de/fh-rating), Bot-Handbücher, [Datenschutzhinweise](https://friendly-helpers.de/datenschutz) und [Nutzungsbedingungen](https://friendly-helpers.de/nutzungsbedingungen) geben weitere Orientierung. Die [öffentliche Statusseite](https://friendly-helpers.de/status) zeigt den zuletzt verfügbaren Dienst- und Datenaktualisierungsstatus samt Prüfzeitpunkt. Sie fasst die Bereiche zusammen. Ist der Bericht älter als 45 Minuten, gilt der Zustand als unbekannt.

## Community-Funktionen

- **Begrüßungen:** einstellbare Textnachrichten für neue Servermitglieder.
- **Quiz Center:** Allgemeinwissen, World of Warships und Clanfragen, mit freien Fragen ohne Punkte oder geplanten gewerteten Quizrunden. Quizranglisten und die Historie abgeschlossener Runden sind verfügbar. „Ranked“ bezeichnet im Quiz Center ein gewertetes Quiz, nicht den WoWS-Gefechtsmodus.
- **Demomodus:** automatische Vorführungen ausgewählter Bot-Befehle in einem festgelegten Kanal. Die Administration bestimmt Befehle, Quellen und Intervalle; vor der Aktivierung ist ein erfolgreicher Test erforderlich.
- **Hilfe:** `/help` erklärt Befehle und verfügbare Verwaltungswerkzeuge. Eine Antwort auf Direktnachrichten gibt Orientierung zur vorgesehenen Bot-Nutzung und ist kein persönlicher Supportchat.

Die [Befehlsreferenz](commands.de.md) führt die verfügbaren Discord-Befehle auf und unterscheidet öffentliche Befehle von der Administration.

## Server-Stats und Clan-Stats

Der Bot kann gesperrte Sprachkanäle als dauerhaft sichtbare Statistikanzeigen pflegen. Server-Stats umfassen beispielsweise Mitglieder, Onlinestatus, aktuell gespielte Spiele und Anzahlen aus den Referenzdaten. Clan-Stats zeigen Mitgliederzahl, Aktivität, Siegrate und Liga eines hinterlegten Clans.

Die Administration wählt die Anzeigen und aktiviert jedes System für ihren Server. Auf neuen Servern beginnen beide Systeme deaktiviert.

## Notification Center

Diese 9 WoWS-Module können in die gewählten Kanäle posten.

| Modul | Zweck |
| --- | --- |
| Schiff des Tages/Abends | Ein geplanter Schiffsvorschlag. |
| Logbuch | Dafür freigegebene neue Artikel. |
| Patch Radar | Ein neu veröffentlichter Schiffsdatenvergleich. |
| Neue Clanmitglieder | Erkannte Beitritte zu einem verknüpften Clan. |
| Clanaustritte | Erkannte Austritte aus einem verknüpften Clan. |
| Spieler der Woche | Wochenauszeichnung anhand vergleichbarer beobachteter Aktivität und Leistung. |
| Aufsteiger der Woche | Wochenauszeichnung anhand beobachteter Fortschritte. |
| Neu erkanntes Schiff | Ein erstmals innerhalb eines verknüpften Clans beobachteter Schiffseinsatz. |
| Clanrekorde | Neue Rekorde der betreffenden Clanmitglieder. |

Wochenauszeichnungen benötigen ausreichend vergleichbare Historie. Eine Aktivierung erzeugt keine Ergebnisse für die vergangene Woche. Tests der beiden Wochenmodule verwenden deutlich gekennzeichnete fiktive Beispiele. Das erneute Einschalten der Logbuchmeldungen versendet keinen Rückstau alter Artikel.

Module, Zielkanäle und verknüpfte Clans werden für jeden Discord-Server getrennt eingestellt. Der Patch Radar bildet die Ausnahme vom üblichen deaktivierten Ausgangszustand: Auf einem neuen Server ist er voreingeschaltet, bleibt aber ohne festgelegten Zielkanal still. Die Bot-Einladung erstellt keine Kanäle automatisch. Dafür nutzt die Administration bei Bedarf die ausdrücklichen Einrichtungswerkzeuge.

## YouTube-Benachrichtigungen

Friendly-Helper kann neue öffentliche Videos ausgewählter YouTube-Kanäle auf deinem Discord-Server ankündigen. Die Funktion ist für **alle bestehenden und zukünftigen Server** mit dem Bot verfügbar, auch ohne Bezug zu World of Warships. Du brauchst weder eine YouTube-Anmeldung noch einen eigenen YouTube-API-Schlüssel oder einen zusätzlichen Discord-Bot.

Öffne `/youtube` ohne Parameter für die privaten Discord-Einstellungen oder wähle YouTube für deinen Server im [Control Panel](https://cp.friendly-helpers.de/). Beide Oberflächen verwalten dieselben Einstellungen. Serverinhaber, Administratoren und Mitglieder mit **Server verwalten** können einen YouTube-Handle, eine Kanal-ID oder einen unterstützten YouTube-Kanallink hinzufügen, einen gemeinsamen Discord-Zielkanal wählen und bei Bedarf für jeden YouTube-Kanal ein anderes Ziel festlegen.

Es gibt **keine feste Obergrenze für die Anzahl der YouTube-Kanäle**. Suche und Seiten halten längere Listen übersichtlich. Jeder Kanal hat eine eigene Aktivierung und eine optionale Einstellung für das letzte Video; zusätzlich gibt es einen Schalter für das gesamte Modul. Deaktiviere einen Kanal, um diese Quelle zu pausieren, oder das Modul, um alle YouTube-Ankündigungen des Servers zu pausieren.

Das Modul startet **auf jedem Server deaktiviert**. Friendly Helpers wird einmal als YouTube-Kanal vorgeschlagen. Du kannst diesen Vorschlag entfernen; er wird anschließend nicht automatisch erneut hinzugefügt. Die Vorbelegung veröffentlicht nichts. Wähle einen Zielkanal und aktiviere das Modul sowie die gewünschten YouTube-Kanäle ausdrücklich.

**Letztes Video veröffentlichen** ist standardmäßig aus. Wenn du die Option vor einem tatsächlichen Wechsel von inaktiv zu aktiv auswählst, kann das letzte geeignete Video dieses Kanals einmal veröffentlicht werden. Das Speichern einer bereits aktiven Einstellung oder ein Zielkanalwechsel fordert keinen weiteren Beitrag mit dem letzten Video an. Ohne diese Option beginnt die Überwachung mit zukünftigen Videos und veröffentlicht keinen Rückstau. Öffentliche Shorts sind enthalten; geplante Livestreams und Premieren warten bis zum tatsächlichen Start und zur öffentlichen Verfügbarkeit.

Der Bot benötigt **Kanal ansehen** und **Nachrichten senden** in jedem Zielkanal. **Links einbetten** ermöglicht YouTube-Vorschauen. Eigene Kanalüberschreibungen gelten auch dann, wenn die Einladung diese Rechte bereits angefordert hat. Ankündigungen folgen der deutschen oder englischen Bot-Sprache des Servers; Einstellungen folgen deiner Discord- beziehungsweise Control-Panel-Sprache.

Siehe das [Bot-Center-Kapitel](https://friendly-helpers.de/bot/youtube) und die [Einrichtungsanleitung](usage.de.md#youtube-benachrichtigungen).

## Control Panel und externe Discord-Server

Im [Control Panel](https://cp.friendly-helpers.de/) verwaltet die berechtigte Serveradministration unterstützte Funktionen nach der Anmeldung mit Discord. Serverinhaber, Administratoren und Mitglieder mit **Server verwalten** können ihre freigegebenen Serverbereiche bedienen. Die nativen Verwaltungscenter in Discord bleiben ebenfalls verfügbar.

Zu den Bereichen gehören Begrüßung, Server-Stats, Clan-Stats, Benachrichtigungen, YouTube, Demomodus und Quiz Center. Die Clanauswahl erfolgt für Clan-Stats, Benachrichtigungen und Clanquiz unabhängig. Einstellungen eines Discord-Servers konfigurieren keinen anderen Server. Externe Communitys können die normalen Bot-Befehle und diese unterstützten Module entsprechend ihren Berechtigungen und Einstellungen nutzen.

Beim ersten Einrichten wählt die Serververwaltung Sprache und Region unabhängig voneinander. `/speak` und die Servereinstellungen im Control Panel steuern die Antwortsprache, `/region` in Discord steuert die WoWS-Region. Ohne gespeicherte Wahl gelten Deutsch und EU. Die persönliche Control-Panel-Sprache bleibt unabhängig.

Deine persönliche Discord-Sprache bestimmt, wie die Befehle heißen. So siehst du auf Deutsch `/meineschiffe` und auf Englisch `/myships`. Die öffentliche Antwort folgt der Bot-Sprache des Servers. Die [Sprachübersicht](languages.de.md) erklärt, welche Sprache für private Antworten und Originalinhalte gilt.

## Operations Center: begrenzte Einführung

Das Operations Center befindet sich in einer begrenzten Einführung und ist kein allgemein freigegebener Dienst. Sein derzeitiger Umfang umfasst Veranstaltungen innerhalb eines einzelnen Discord-Servers mit Terminboard, Zusagen, Interessensbekundungen, Warteliste und Organisatorenwerkzeugen. Optionale Erinnerungen gehören zu diesem kontrollierten Umfang. Vollständige Nutzertests in Discord und eine breitere Freigabe stehen noch aus.

Serverübergreifende Partnerschaften, externe Einladungen, öffentliche Webanmeldung und automatische Anwesenheitserkennung sind keine freigegebenen Funktionen.

## Datenverfügbarkeit

Öffentliche WoWS-Statistiken und Spielreferenzen werden fortlaufend aktualisiert und in Bot und Webseite verwendet. Datenalter, Stichprobengröße, Privatsphäreeinstellungen und unvollständige Abdeckung können einzelne Ansichten beeinflussen. Ein privates Profil, eine fehlende Beobachtung oder eine nicht verfügbare Kennzahl belegen keine Nullaktivität.

Das Profil eines inaktiven oder zurückkehrenden Spielers kann einen Statushinweis zeigen, während ausführliche Statistiken nicht verfügbar sind oder wiederaufgebaut werden. Ein Profilaufruf garantiert keinen sofortigen Wiederaufbau. Das Profil unterscheidet diesen Zustand von einem privaten Profil oder einem tatsächlichen Nullergebnis.

Die Funktionen werden über den betriebenen Dienst genutzt. Dieses öffentliche Repository enthält ausschließlich Dokumentation und Präsentationsmaterial.
