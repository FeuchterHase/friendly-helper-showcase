# So hängt Friendly Helpers zusammen

[English](architecture.md) · **Deutsch** · [Start](../README.de.md)

YouTube ergänzt: 5. Dezember 2026. Dieser öffentliche Überblick erklärt die Aufgaben der Bestandteile; er ist keine Implementierungs- oder Betriebsanleitung.

## Von Informationen zu nützlichen Ansichten

| Bestandteil | Aufgabe im Projekt | Sichtbares Ergebnis |
| --- | --- | --- |
| Spielinformationen | Referenzen zu Schiffen, Kommandanten, Karten und Spieländerungen | Profile, Vergleiche, Forschungsinformationen und darauf gestützte Quizfragen |
| Spieler- und Clandaten | Spielstatistiken und Mitgliedschaftsinformationen im Rahmen der verfügbaren Quellenabdeckung | Profile, Rekorde, Ranglisten und Aktivitätsübersichten |
| Hintergrundaktualisierung | Pflegt Daten und bereitet wiederkehrende Auswertungen unabhängig von einzelnen Besuchern vor | Wiederverwendbare Ergebnisse mit je nach Funktion unterschiedlicher Datengrundlage und Aktualität |
| Webseite | Macht ausführliche Informationen durchsuchbar und vergleichbar | Deutsche und englische Seiten, helle und dunkle Darstellung, Filter, Diagramme und teilbare Vergleiche |
| Discord-Bot | Bringt kompakte Informationen und konfigurierte Communityfunktionen auf einen Server | Deutsche oder englische Befehle und Antworten, Weblinks, Quizrunden, Statistiken und Benachrichtigungen |
| Control Panel | Bietet berechtigten Administratoren unterstützte Servereinstellungen | Eine deutsche oder englische Oberfläche für Serverauswahl, Funktionskonfiguration und Bot-Sprache |
| YouTube-Benachrichtigungen | Folgt öffentlichen Videos der von jedem Server ausgewählten Kanäle | Videoankündigungen in gewählten Discord-Zielen, verwaltet über `/youtube` oder das Control Panel |
| Redaktionelles Logbuch | Ergänzt vom Projekt ausgewählte Artikel, Anleitungen und Einordnungen | Veröffentlichte Artikel, freigegebene Übersetzungen, passende Referenzen und RSS |
| PatchRadar | Zeigt veröffentlichte Vergleiche ausgewählter Spielversionen | Schiffsänderungen und deren Historie auf der Webseite, im Bot und in konfigurierten Benachrichtigungen |
| Clan Center | Erschließt bekannte EU-Clans und vergleicht Suchvorlieben mit verfügbaren Nachweisen | Explorer und Match mit Filtern, Clanprofilen, Vergleichen und Angaben zur Abdeckung |
| FH Mods | Stellt vier alternative Ribbon-Stile für World of Warships vor | Vorschauen, Downloads und Installationsanleitungen |

Ein Spieler kann ein kompaktes Discord-Profil aufrufen und dem Link zur ausführlichen Webansicht folgen. Ein veröffentlichter PatchRadar-Vergleich lässt sich auf der Webseite lesen und auf einem Server mit eingerichteter Benachrichtigung ankündigen. Ein Logbuchartikel kann auf die behandelten Schiffe und Kommandanten verweisen.

Eine Community kann [YouTube-Benachrichtigungen](features.de.md#youtube-benachrichtigungen) auch ohne WoWS-Funktionen nutzen. Discord-Einstellungen und Control Panel verwalten dieselbe YouTube-Konfiguration. Das Modul ist für jeden Server verfügbar und startet deaktiviert; die Administration entscheidet über Quellen, Zielkanäle und Aktivierung.

## Gemeinsame Informationen, unterschiedliche Aufgaben

Bot, Webseite und Hintergrundverarbeitung nutzen eine gemeinsame Informationsbasis. Ihre Ansichten bedienen unterschiedliche Bedürfnisse und bieten nicht zwangsläufig identische Bedienelemente oder jede Kennzahl. Die Aktualisierung bedeutet keine sekundengenauen Livestatistiken.

Schiffseigenschaften beschreiben ein Schiff; beobachtete Statistiken beschreiben die Spieler und Gefechte, die eine Auswertung erfasst. Ein neuer Eintrag im Spieldatenkatalog belegt für sich allein nicht, dass ein Schiff im Spiel erhältlich geworden ist.

PatchRadar veröffentlicht vorbereitete und geprüfte Vergleiche. Seine Benachrichtigungen kündigen einen veröffentlichten Vergleich an; daraus folgt keine automatische Analyse oder Veröffentlichung jedes Spielupdates.

Das Clan Center verwendet einen regelmäßig vorbereiteten Suchbestand. Seine Nachweise und Aktualisierungszeit können von einem anschließend geöffneten Clanprofil abweichen. Matches beschreiben die gewählten statistischen Vorlieben; sie sind keine Mitgliedervermittlung und kein Versprechen über den sozialen Charakter einer Community.

## Getrennte Sprachwahl

Webseite und Control Panel bieten jeweils eine persönliche deutsche oder englische Oberfläche. Serverinhaber und Mitglieder mit **Server verwalten** wählen die Bot-Sprache ihres Servers über `/speak` oder das Control Panel. Neue Server starten auf Deutsch; eine persönliche Oberflächenwahl ändert die Bot-Sprache des Servers nicht.

Öffentliche Bot-Antworten und automatische Nachrichten verwenden die Bot-Sprache des Servers. Die von Discord angezeigten Slash-Befehlsnamen und unterstützte private Antworten richten sich nach der persönlichen Discord-Sprache. Englische redaktionelle Artikel benötigen eine eigene Freigabe; fehlt eine freigegebene englische Fassung, verwendet die automatische Ankündigung das deutlich gekennzeichnete deutsche Original. Eigene Communitytexte und Eigennamen behalten ihren ursprünglichen Wortlaut. Ausschließlich dem Projektinhaber zugängliche Control-Panel-Bereiche bleiben deutsch.

Die [Sprachübersicht](languages.de.md) beschreibt den aktuellen Umfang und die Abnahmegrenzen. Eine Übersetzung ändert nicht die Verfügbarkeit einer Funktion: Das Operations Center bleibt in der begrenzten Einführung.

## Öffentliche Dienste und Verwaltungszugriff

Die [Webseite](https://friendly-helpers.de/) stellt öffentliche Informationen bereit. Das [Control Panel](https://cp.friendly-helpers.de/) benötigt eine Discord-Anmeldung und passende Serverberechtigungen. Wer den Bot zu einer anderen Community hinzufügt, erhält damit keinen Verwaltungszugriff auf andere Server.

Öffentliche Datenschnittstellen unterstützen die eigenen Webansichten und Statusinformationen. Dieses Repository bietet keinen Entwickler-API-Vertrag, kein Integrations-SDK und keine Anleitung zum Nachbau des Dienstes. Die [Statusseite](https://friendly-helpers.de/status) ist der öffentliche Einstieg für Betriebsinformationen; ihr Momentbild ist weder eine Verfügbarkeitsgarantie noch eine Offenlegung des internen Monitorings.

## Grenze der Dokumentation

Sämtliche Entwicklungsquellen, Konfigurationen, Betriebsverfahren und Implementierungsdetails bleiben privat. Dieses Repository beschreibt veröffentlichtes Verhalten und klar gekennzeichnete Verfügbarkeitsgrenzen. Unveröffentlichte Arbeiten und andere getrennt betriebene Dienste gehören nicht zum öffentlichen Funktionsumfang von Friendly Helpers.

Weiter zu [Funktionen](features.de.md), [Nutzung](usage.de.md), [Sprachen](languages.de.md) oder [Datenschutz und Veröffentlichungsumfang](privacy.de.md).
