# Erste Schritte

[English](usage.md) · [Projektübersicht](../README.de.md) · [Befehlskatalog](commands.de.md)

Friendly Helpers wird als gehostetes Projekt angeboten. Nutze die Website direkt, lade Friendly-Helper auf deinen Discord-Server ein und verwalte seine Funktionen im Control Panel. Dieses Repository enthält öffentliche Dokumentation; es stellt die Software nicht zur Installation oder zum Selbsthosting bereit.

Website, Discord-Bot und Control Panel unterstützen Deutsch und Englisch. Du kannst die Sprache der Website, des Control Panels und deines Discord-Clients unabhängig von der Bot-Sprache des Servers wählen. [So funktionieren die Spracheinstellungen](languages.de.md).

## Die Website kennenlernen

Öffne das [Wiki](https://friendly-helpers.de/wiki). Für die Spielersuche wählst du [EU](https://friendly-helpers.de/players) oder [NA](https://friendly-helpers.de/na/players), für die Clansuche [EU](https://friendly-helpers.de/clan) oder [NA](https://friendly-helpers.de/na/clan). Suche den Namen in der Region, in der du spielst. Im EU-Profil findest du bei ausreichenden Daten die Leistungsentwicklung je Modus. Die [Rating-Erklärung](https://friendly-helpers.de/fh-rating) beschreibt FH und PR.

## Den Bot einladen

1. Öffne die offizielle [Bot-Einladungsseite](https://friendly-helpers.de/bot/invite) und wähle **Bot zu Discord hinzufügen**.
2. Wähle einen Server, den du verwalten darfst, und schließe die Discord-Autorisierung ab.
3. Bei der ersten Einrichtung hat der Inhaber oder ein Mitglied mit **Server verwalten** zehn Minuten Zeit, im Systemkanal **Einrichten / Set up** zu wählen. Der Bot muss den Kanal sehen, Nachrichten senden und Links einbetten dürfen.
4. Nur du siehst die nächsten Schritte. Wähle zuerst Deutsch oder Englisch, danach EU oder NA. Bestätige beide Angaben. Ein Abbruch vor dem Speichern übernimmt keine Auswahl.
5. Prüfe die Vorschau. Die automatische Einrichtung für das Logbuch, Patch Radar, das Schiff des Abends und die Serverstatistiken kannst du überspringen. Du kannst diese Funktionen später einzeln einrichten.

**Kein Button?** Ohne geeigneten Systemkanal gibt es keine automatische Direktnachricht. Eine erneute Einladung setzt einen bekannten Server nicht zurück. `/speak` oder die Bot-Sprache in den Servereinstellungen des Control Panels ändern die öffentlichen Antworten. `/region` in Discord zeigt oder ändert die Standardregion. Ohne gespeicherte Wahl greifen Deutsch und EU. `/help` führt über **Server einrichten** zur Vorschau. [Einrichtung im Detail](https://friendly-helpers.de/bot/einrichtung)

**Erstes Beispiel** · Probiere `/klone schiff:Hornet B` aus. [Schiffe & Technik](https://friendly-helpers.de/bot/tutorials#schiffe) führt dich durch die Befehle. Die Kapitel sind ohne externen Player erreichbar. Erst mit „Video laden“ verbindest du dich mit YouTube.

Die angezeigten Befehlsnamen folgen deiner persönlichen Discord-Sprache. So wird `/meineschiffe` bei englischer Discord-Sprache als `/myships` angezeigt, unabhängig von der Sprache öffentlicher Botantworten. Die Discord-Sprache änderst du unter **Benutzereinstellungen → Sprache**.

Der Bot benötigt keine **Administrator**-Berechtigung. Sein Zugriff auf die gewählten Kanäle muss die gewünschten Funktionen erlauben. Private Kanäle können eigene Berechtigungsanpassungen benötigen. Das Anlegen von Statistik- oder Benachrichtigungskanälen setzt die entsprechende Kanalverwaltungsberechtigung voraus.

Die Einladung erstellt nicht automatisch Statistikkanäle und startet keine Begrüßungen, YouTube-Ankündigungen, Quizfragen oder Vorführungen. YouTube startet auf jedem Server deaktiviert. Auf neu hinzugefügten Servern ist Patch Radar bereits eingeschaltet, bleibt aber ohne eingerichteten Zielkanal still. Prüfe diese Einstellung, wenn du Benachrichtigungsziele auswählst.

## Deinen Server einrichten

1. Öffne das [Control Panel](https://cp.friendly-helpers.de/).
2. Melde dich mit Discord an und wähle deinen Server. Friendly-Helper muss dort Mitglied sein. Du musst den Server besitzen oder **Administrator** beziehungsweise **Server verwalten** haben.
3. Wähle am Sprachschalter deine bevorzugte Control-Panel-Sprache. Sie gilt für deine eigene Oberfläche; die Bot-Sprache wird separat im Serverdashboard eingestellt.
4. Öffne die gewünschte Funktion, wähle Zielkanal und Optionen und speichere deine Änderungen.
5. Wenn ein Test angeboten wird, prüfe die markierte Ausgabe in Discord vor der regelmäßigen Nutzung. Quiz und Demomodus benötigen vor der Aktivierung einen erfolgreichen Test.

Bei deutscher Discord-Sprache ist die Einrichtung auch direkt über `/welcome einrichten`, `/serverstats einrichten`, `/clanserverstats einrichten`, `/notifications einrichten`, `/youtube`, `/demomodus einrichten` und `/quiz einrichten` möglich. Der [Befehlskatalog](commands.de.md) nennt die englischen Entsprechungen. Diese privaten Dialoge folgen deiner Discord-Sprache.

Die Einstellungen gelten für den ausgewählten Discord-Server. Die Clanauswahl für Clan-Statistiken, Benachrichtigungen und Clan-Quiz ist getrennt: Eine Auswahl in einem Bereich richtet die anderen nicht mit ein.

## Begrüßung und Statistiken

**Welcome** sendet neuen Mitgliedern eine anpassbare Textbegrüßung im gewählten Kanal. Entscheide, ob das neue Mitglied erwähnt werden soll, prüfe die Vorschau und sende vor der Aktivierung einen Test.

**Server-Statistiken** zeigen ausgewählte Zahlen und Aktivitätsangaben in verwalteten Kanalnamen. **Clan-Statistiken** können Mitgliederzahlen, Aktivität, Siegrate und Liga verknüpfter Clans anzeigen. Wähle die gewünschten Anzeigen aus und gib Aktualisierungen etwas Zeit. Das Deaktivieren einer Statistik-Anzeige entfernt ihre verwalteten Kanäle.

## Benachrichtigungen

Wähle für jedes Modul einen Zielkanal und Status. Im Control Panel lassen sich vorhandene Ziele auswählen. Zum Anlegen der Standardkanäle verwendest du `/notifications setup` in Discord und wählst ausdrücklich die Erstellung aus.

| Modul | Was Mitglieder erhalten |
| --- | --- |
| Schiff des Tages | Ein ausgewähltes Schiff mit wichtigen Angaben und Links. |
| Logbuch | Neu angekündigte Beiträge aus dem Friendly-Helpers-Logbuch. |
| Patch Radar | Eine Nachricht, wenn ein neuer Vergleich von Schiffsänderungen veröffentlicht wird. |
| Clanbeitritte | Eine Nachricht über einen erkannten Clanbeitritt. |
| Clanaustritte | Eine Nachricht über einen erkannten Clanaustritt. |
| Spieler der Woche | Eine wöchentliche Auszeichnung auf Grundlage gemessener Aktivität und Leistung. |
| Aufsteiger der Woche | Eine wöchentliche Auszeichnung für gemessenen Fortschritt. |
| Neue Schiffsnutzung im Clan | Eine Nachricht über die erstmals beobachtete Nutzung eines Schiffs im Clan. |
| Clanrekorde | Eine Nachricht über eine erkannte Änderung eines Clanrekords. |

Clanbezogene Module benötigen eine eigene Clanauswahl und ausreichend verfügbare Daten. Wochenauszeichnungen setzen vergleichbare Beobachtungen über einen Zeitraum voraus; die Aktivierung erzeugt noch keine vollständige Vorwoche. Einzelheiten stehen im [Benachrichtigungsleitfaden mit Wochenbewertung](https://friendly-helpers.de/notifications).

Logbuch-Ankündigungen wählen den jüngsten passenden Beitrag und versenden keinen Rückstau älterer Beiträge. Sie folgen der Bot-Sprache des Servers: Englische Server erhalten eine verfügbare, freigegebene englische Fassung, andernfalls ein deutlich gekennzeichnetes deutsches Original. Eine spätere Übersetzung löst keine zweite Ankündigung aus. Where-Winds-Meet-Ankündigungen und die Logbuch-Diskussionsschaltflächen sind auf den Friendly-Helpers-Communityserver begrenzt.

## YouTube-Benachrichtigungen

YouTube ist auf jedem Server mit Friendly-Helper verfügbar, auch ohne Bezug zu World of Warships. Du brauchst keinen eigenen API-Schlüssel, keine YouTube-Anmeldung und keinen weiteren Bot.

1. Öffne als Serverinhaber oder Mitglied mit **Administrator** oder **Server verwalten** `/youtube` ohne Parameter in Discord oder wähle deinen Server und YouTube im [Control Panel](https://cp.friendly-helpers.de/).
2. Prüfe den einmalig zur Einrichtung vorgeschlagenen YouTube-Kanal von Friendly Helpers. Behalte oder entferne ihn. Nach dem Entfernen erscheint er nur wieder, wenn du ihn selbst hinzufügst.
3. Füge die gewünschten Kanäle über einen YouTube-Handle wie `@Friendly-Helpers`, eine Kanal-ID oder einen unterstützten YouTube-Kanallink hinzu. Du kannst beliebig viele Kanäle einrichten; mit Suche und Seiten bleibt die Liste übersichtlich.
4. Wähle einen bestehenden Discord-Textkanal als Standardziel. Bei Bedarf legst du für einen einzelnen YouTube-Kanal einen abweichenden Zielkanal fest. Der Bot benötigt dort **Kanal ansehen** und **Nachrichten senden**; **Links einbetten** ermöglicht Vorschauen. Prüfe auch die eigenen Berechtigungsüberschreibungen des Zielkanals.
5. Entscheide für jede Quelle **vor ihrer Aktivierung**, ob du **Letztes Video veröffentlichen** einschalten möchtest. Die Option ist standardmäßig aus. Wenn sie eingeschaltet ist, kann bei einem tatsächlichen Wechsel von inaktiv zu aktiv einmal das letzte geeignete Video veröffentlicht werden. Ohne diese Option beginnt die Überwachung mit zukünftigen Videos und sendet keine älteren Uploads.
6. Aktiviere die gewünschten YouTube-Kanäle und das gesamte Modul. Speichere deine Änderungen im Control Panel. Aktualisiere nach Abschluss einer Aktion die Discord-Einstellungen oder prüfe ihren Status im Control Panel. Beide Oberflächen verwenden dieselbe Konfiguration.
7. Sende bei Bedarf ausdrücklich einen markierten Test an den Zielkanal und prüfe das Ergebnis. Deaktiviere eine Quelle, um sie zu pausieren, oder das Modul, um alle YouTube-Ankündigungen auf diesem Server zu pausieren.

Auf bestehenden und neuen Servern startet das Modul deaktiviert; die Kanalvorbelegung veröffentlicht für sich allein nichts. Eine bereits aktive Konfiguration erneut zu speichern oder den Zielkanal zu ändern, sendet das letzte Video nicht erneut. Ankündigungen verwenden die deutsche oder englische Bot-Sprache des Servers. Öffentliche Shorts sind enthalten; geplante Livestreams und Premieren warten bis zum tatsächlichen öffentlichen Start. Das [Bot Center](https://friendly-helpers.de/bot/youtube) erklärt die Funktion ausführlich.

## Quiz und Vorführungen

**Quiz:** Wähle Allgemeinwissen, World of Warships oder das Clan-Quiz. Fragen und Antwortanzeigen unterstützen die deutsche oder englische Bot-Sprache des Servers; der Allgemeinwissensbestand umfasst 200 Fragen. Lege einen Kanal und die passenden Optionen fest, teste und aktiviere bei Bedarf freie Fragen. Freie Fragen vergeben keine Punkte. Für eine gewertete Sitzung planst du eine Ranked-Quizrunde separat. Bei deutscher Discord-Sprache zeigen `/quiz rangliste` und `/quiz verlauf` Punkte und bisherige Runden. Ranked-Quizpunkte sind von Ranked-Statistiken in World of Warships getrennt.

**Demomodus:** Wähle einen Kanal, Spieler- und Clanquellen, ein Intervall und die gewünschten Vorführungen. Sende einen Test, prüfe das Ergebnis und aktiviere den Zeitplan. Die 16 verfügbaren Funktionen zeigen echte Botergebnisse; Demonachrichten lösen keine Erwähnungen aus. Ein Kanalwechsel erfordert einen neuen Test.

## Operations Center

Auf ausgewählten Servern plant ihr Termine mit einem gemeinsamen Discord-Board. Ihr könnt euch anmelden, Interesse zeigen, auf einer Warteliste eintragen und freiwillig persönliche Erinnerungen einschalten. Die Termine gehören jeweils zu einem Server. Mehr zur begrenzten Einführung und zur Einrichtung im [Operations Center](https://friendly-helpers.de/bot/operations).

Die Verwaltungsrechte sind enger als bei gewöhnlichen Einstellungen: Serverinhaber, Administratoren und ausdrücklich freigegebene Organisatoren verwalten Veranstaltungen. **Server verwalten** allein reicht dafür nicht. Netzwerkpartnerschaften, externe Einladungen, Teilnehmeranmeldungen auf der Website und automatische Anwesenheitserfassung sind derzeit nicht verfügbar.

## Wenn etwas fehlt

- **Sprache oder Region** · Die angezeigten Namen folgen deiner Discord-Sprache. Wähle bei einer abweichenden Spielregion zuerst das Regionsfeld und danach den Namen. Vorhandene EU-Clanverknüpfungen bleiben auf EU.
- **Der Server fehlt im Control Panel:** Prüfe, ob der Bot noch Mitglied ist und dein Discord-Konto die erforderlichen Serverrechte besitzt.
- **Ein Kanal fehlt oder ein Beitrag kommt nicht an:** Prüfe den Kanalzugriff des Bots, den gewählten Zielkanal und den Status der Funktion. Clanmodule können außerdem auf ausreichende Daten warten.
- **Eine längere Übersicht kommt nicht an:** Erlaube Direktnachrichten des Bots und versuche den Befehl erneut.
- **Ein Spieler liefert kein nutzbares Ergebnis:** Prüfe, ob das Profil öffentlich ist und Daten für den gewählten Modus vorliegen. Fehlende Daten sind kein Nullwert.
- **Du brauchst Hilfe:** Beginne mit `/help` und dem [Befehlskatalog](commands.de.md). Bei Servereinstellungen helfen die Administratoren deines Servers. Projektfeedback kannst du über die [öffentlichen Issues](https://github.com/FeuchterHase/friendly-helper-showcase/issues) geben.

Die automatische Direktnachricht von Friendly-Helper dient nur der Orientierung. Sie führt kein Supportgespräch und leitet deine Nachricht nicht weiter. Die [Datenschutzhinweise](privacy.de.md) verlinken die öffentliche Erklärung des Projekts.
