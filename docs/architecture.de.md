# So hängt Friendly Helpers zusammen

[English](architecture.md) · **Deutsch** · [Start](../README.de.md)

Stand: 24. Oktober 2026. Dieser öffentliche Überblick erklärt die Aufgaben der Bestandteile; er ist keine Implementierungs- oder Betriebsanleitung.

## Von Informationen zu nützlichen Ansichten

| Bestandteil | Aufgabe im Projekt | Sichtbares Ergebnis |
| --- | --- | --- |
| Spielinformationen | Referenzen zu Schiffen, Kommandanten, Karten und Spieländerungen | Profile, Vergleiche, Forschungsinformationen und darauf gestützte Quizfragen |
| Spieler- und Clandaten | Spielstatistiken und Mitgliedschaftsinformationen im Rahmen der verfügbaren Quellenabdeckung | Profile, Rekorde, Ranglisten und Aktivitätsübersichten |
| Hintergrundaktualisierung | Pflegt Daten und bereitet wiederkehrende Auswertungen unabhängig von einzelnen Besuchern vor | Wiederverwendbare Ergebnisse mit je nach Funktion unterschiedlicher Datengrundlage und Aktualität |
| Webseite | Macht ausführliche Informationen durchsuchbar und vergleichbar | Deutsche und englische Seiten, Filter, Diagramme und teilbare Vergleiche |
| Discord-Bot | Bringt kompakte Informationen und konfigurierte Communityfunktionen auf einen Server | Befehle, Weblinks, Quizrunden, Statistiken und Benachrichtigungen |
| Control Panel | Bietet berechtigten Administratoren unterstützte Servereinstellungen | Serverauswahl, Funktionskonfiguration und Verwaltungsfunktionen |
| Redaktionelles Logbuch | Ergänzt vom Projekt ausgewählte Artikel, Anleitungen und Einordnungen | Veröffentlichte Artikel, freigegebene Übersetzungen, passende Referenzen und RSS |
| PatchRadar | Zeigt veröffentlichte Vergleiche ausgewählter Spielversionen | Schiffsänderungen und deren Historie auf der Webseite, im Bot und in konfigurierten Benachrichtigungen |

Ein Spieler kann ein kompaktes Discord-Profil aufrufen und dem Link zur ausführlichen Webansicht folgen. Ein veröffentlichter PatchRadar-Vergleich lässt sich auf der Webseite lesen und auf einem Server mit eingerichteter Benachrichtigung ankündigen. Ein Logbuchartikel kann auf die behandelten Schiffe und Kommandanten verweisen.

## Gemeinsame Informationen, unterschiedliche Aufgaben

Bot, Webseite und Hintergrundverarbeitung nutzen eine gemeinsame Informationsbasis. Ihre Ansichten bedienen unterschiedliche Bedürfnisse und bieten nicht zwangsläufig identische Bedienelemente oder jede Kennzahl. Die Aktualisierung bedeutet keine sekundengenauen Livestatistiken.

Schiffseigenschaften beschreiben ein Schiff; beobachtete Statistiken beschreiben die Spieler und Gefechte, die eine Auswertung erfasst. Ein neuer Eintrag im Spieldatenkatalog belegt für sich allein nicht, dass ein Schiff im Spiel erhältlich geworden ist.

PatchRadar veröffentlicht vorbereitete und geprüfte Vergleiche. Seine Benachrichtigungen kündigen einen veröffentlichten Vergleich an; daraus folgt keine automatische Analyse oder Veröffentlichung jedes Spielupdates.

## Öffentliche Dienste und Verwaltungszugriff

Die [Webseite](https://friendly-helpers.de/) stellt öffentliche Informationen bereit. Das [Control Panel](https://cp.friendly-helpers.de/) benötigt eine Discord-Anmeldung und passende Serverberechtigungen. Wer den Bot zu einer anderen Community hinzufügt, erhält damit keinen Verwaltungszugriff auf andere Server.

Öffentliche Datenschnittstellen unterstützen die eigenen Webansichten und Statusinformationen. Dieses Repository bietet keinen Entwickler-API-Vertrag, kein Integrations-SDK und keine Anleitung zum Nachbau des Dienstes. Die [Statusseite](https://friendly-helpers.de/status) ist der öffentliche Einstieg für Betriebsinformationen; ihr Momentbild ist weder eine Verfügbarkeitsgarantie noch eine Offenlegung des internen Monitorings.

## Grenze der Dokumentation

Sämtliche Entwicklungsquellen, Konfigurationen, Betriebsverfahren und Implementierungsdetails bleiben privat. Dieses Repository beschreibt veröffentlichtes Verhalten und klar gekennzeichnete Verfügbarkeitsgrenzen. Unveröffentlichte Arbeiten und andere getrennt betriebene Dienste gehören nicht zum öffentlichen Funktionsumfang von Friendly Helpers.

Weiter zu [Funktionen](features.de.md), [Nutzung](usage.de.md), [Sprachen](languages.de.md) oder [Datenschutz und Veröffentlichungsumfang](privacy.de.md).
