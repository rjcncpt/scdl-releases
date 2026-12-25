# Features

Vollständige Übersicht aller Funktionen des SC Desktop Launcher (SCDL), mit Erklärung und Fundstelle in der Oberfläche. Stand: Dezember 2026.

Zurück zu: [README](../README.md)

🌐 **Deutsch** · [English](Features.en.md)

Reihenfolge nach dem, was man im Launcher zuerst sieht bzw. benutzt, nicht nach technischer Wichtigkeit.

## Einteilung

Der SCDL besteht aus drei Schichten:

- **Kern:** immer dabei, nicht abschaltbar.
- **Module:** im Setup enthalten, in den Einstellungen unter „Module / Add-Ons“ einzeln abschaltbar.
- **Add-ons:** nicht im Setup, im Setup wählbar oder später nachinstallierbar. Standardmäßig aus.

| Funktion | Schicht | Standard | Status |
|---|---|---|---|
| Installationen und Kanäle, Übersetzung je Kanal | Kern | an | |
| Schutz der `global.ini`, Hintergrund-Updates, Launcher-Selbstupdate | Kern | an | |
| Ampelstatus, Tray-Icon | Kern | an | |
| Erststart-Assistent, Einstellungen, Themes, Oberflächensprachen | Kern | an | |
| Statistiken (Patches, Wartungen, Störungen) | Kern | an | |
| SC-Einstellungen | Kern | an | |
| Problembehandlung, Fehler melden | Kern | an | |
| Streamer-Modus | Kern | aus | |
| Fernsteuerung (`--do=`), Kommandozeile | Kern | an | |
| Sprachübersetzung | Modul | an | |
| INI-Injections: Baupläne, Strings, Item-Werte | Modul | an | |
| Dashboard | Modul | an | |
| Spielstatistik | Modul | an | |
| Profil-Backup | Modul | an | |
| Cache Cleaner | Modul | an | |
| Systeminfo | Modul | an | |
| Hangar | Modul | an | |
| PC-Check | Modul | an | Beta |
| Suche | Modul | an | |
| Kanal-Schnellschalter | Modul | aus | experimentell |
| Startprogramme | Add-on | aus | |
| Achsen & Kurven | Add-on | aus | Alpha |
| Tastenbelegung (mit Tastaturkarte) | Add-on | aus | Alpha |
| Overlay | Add-on | aus | Beta |
| SC-Telemetrie | Add-on | aus | Beta |
| App SC Telemetry (eigenständig) | eigene App | | Beta |

## Inhalt

- [Einteilung](#einteilung)
- [Ersteinrichtung](#ersteinrichtung)
- [Dashboard](#dashboard)
- [Übersetzung](#übersetzung)
- [Kanäle und Status](#kanäle-und-status)
- [Baupläne](#baupläne)
- [Strings und Item-Werte](#strings-und-item-werte)
- [Hintergrund-Updates](#hintergrund-updates)
- [Profil-Backup](#profil-backup)
- [Spielstatistik](#spielstatistik)
- [Statistiken](#statistiken)
- [Problembehandlung](#problembehandlung)
- [SC-Einstellungen](#sc-einstellungen)
- [Startprogramme](#startprogramme)
- [Cache Cleaner](#cache-cleaner)
- [Systeminfo](#systeminfo)
- [Overlay](#overlay)
- [SC-Telemetrie](#sc-telemetrie)
- [Achsen & Kurven und Tastenbelegung](#achsen--kurven-und-tastenbelegung)
- [Streamer-Modus](#streamer-modus)
- [Hangar](#hangar)
- [PC-Check](#pc-check)
- [Suche](#suche)
- [Add-ons](#add-ons)
- [Barrierefreiheit](#barrierefreiheit)
- [Was ist neu](#was-ist-neu)
- [Oberfläche und Fenster](#oberfläche-und-fenster)
- [Fernsteuerung](#fernsteuerung)
- [Kommandozeile und Diagnose](#kommandozeile-und-diagnose)

---

## Ersteinrichtung

### Erststart-Wizard

Beim allerersten Start führt ein Assistent Schritt für Schritt durch die Einrichtung: Oberflächensprache, Weg (Express mit Vorschlägen oder jeder Schritt einzeln), Installationspfade, Übersetzung je Kanal, Module, Add-ons, Baupläne und Optionen. Kein technisches Vorwissen nötig.

**Wie erreichen:** Startet automatisch beim ersten Programmstart. Danach über „Einstellungen zurücksetzen" erneut auslösbar.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/029ce231-aa35-49ce-ad68-6a4fb98b9af2" />

---

## Dashboard

### Kachel-Übersicht

Info-Spalte und Kacheln im Hauptfenster, das Erste, was man nach dem Start sieht. Zeigt auf einen Blick die wichtigsten Kennzahlen: Kanal-Status, letzte Backups, Spielzeit, Bauplan-Fortschritt und weitere frei wählbare Kacheln.

Statt des Dashboards gibt es auch die Startseite „Fokus“: Kanal, Zustand, Start-Button, ein Ticker und wenige Kacheln. Umschalten unter Einstellungen → „Darstellung“ → „Erscheinungsbild“.

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-startseite-fokus.webp"><img width="900" alt="Startseite Fokus" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-startseite-fokus.webp" /></a>

**Wie erreichen:** Hauptfenster → Reiter „Dashboard“. Welche Kacheln erscheinen und in welcher Reihenfolge, legt „Dashboard einrichten“ per Drag-and-drop fest (Widgets, Info-Spalte, Kanäle, Einstellungen).

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/18a14b93-0f47-4436-8044-cc4c7e812715" />

<img width="1254" height="776" alt="dashboard" src="https://github.com/user-attachments/assets/937d5245-1895-4924-9fd5-e37b0688fb21" />

Weitere Kacheln: **Übersetzung** (Status je Kanal mit Ampelpunkt, Spielversion und Update-Knopf), **Standort** (letzter Ort aus der `Game.log`: Start einer Quantenroute oder geöffnetes Inventar) und **Eingabegeräte** (angeschlossene Joysticks und Gamepads, mit Add-on „Tastenbelegung“ auch, ob die Joystick-Reihenfolge noch stimmt).

---

## Übersetzung

### Automatische Pfaderkennung

Findet die Star-Citizen-Installation selbstständig, ohne dass man Ordner suchen muss.

**Wie erreichen:** Läuft automatisch beim Start und im Ersteinrichtungs-Assistenten.

### Manuelle Pfadeinstellung

Wer eine ungewöhnliche Installation hat (z. B. auf einem Zweitlaufwerk oder über einen Symlink), kann den Pfad je Kanal von Hand setzen.

**Wie erreichen:** Einstellungen → Reiter „Installationen" → Pfad bearbeiten.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/7abdd069-1763-47fb-94fa-1beabb7dfa90" />

### Sprachvarianten

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-sprache-waehlen.webp"><img width="900" alt="Sprache wählen" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-sprache-waehlen.webp" /></a>

Pro Kanal ist eine Übersetzungsquelle aktiv. Dahinter steht entweder eine Übersetzung aus dem Katalog (Deutsch, Deutsch+, Schwiizerdütsch, Français, Italiano, Português, 日本語, Українська, Englisch direkt aus der `Data.p4k`) oder eine selbst eingetragene https-Adresse oder Datei. Fremde Quellen sind mit Anbieter und Haftungshinweis gekennzeichnet. Installierte Sprachdateien hält der Launcher per Versionsabgleich (ETag) automatisch aktuell.

**Wie erreichen:** Einstellungen → Reiter „Sprachen" → Quelle je Kanal wählen, oder im Hauptfenster über „Sprache wählen" aus dem Katalog übernehmen.

### Übersetzung reparieren

Setzt die Übersetzung eines Kanals zurück und installiert sie neu. Hilfreich, wenn ein Spiel-Update die `global.ini` überschrieben hat.

**Wie erreichen:** Hauptfenster → Kanal-Kachel → „Reparieren".

---

## Kanäle und Status

### Mehrkanal-Verwaltung

LIVE, HOTFIX, PTU und TECH-PREVIEW werden getrennt behandelt: eigener Pfad, eigene Sprachquelle, eigener Ampelstatus, eigenes Backup. HOTFIX teilt sich die Sprachquelle mit LIVE. PTU und TECH-PREVIEW nutzen eine Mischdatei: die deutsche LIVE-Übersetzung, fehlende Zeilen kommen englisch aus der `Data.p4k` des Kanals. Baupläne gibt es für LIVE und HOTFIX.

**Wie erreichen:** Kanal-Kacheln im Hauptfenster, ein Reiter je Kanal.

### Ampelstatus je Kanal

Grün, Gelb, Rot oder Grau zeigt je Kanal getrennt auf einen Blick, ob eine Übersetzung aktuell, veraltet, fehlerhaft oder nicht eingerichtet ist.

**Wie erreichen:** Sichtbar direkt an jeder Kanal-Kachel im Hauptfenster und am Tray-Icon.

### Kanal-Schnellschalter (experimentell)

Ein Power-Schalter direkt am Kanal-Header, um eine Übersetzung schnell an- oder abzuschalten, ohne die Einstellungen zu öffnen.

**Wie erreichen:** Einstellungen → „Module / Add-Ons“ → „SC-Installationen de-/aktivieren“ einschalten (standardmäßig aus), danach Schalter am Kanal-Header. Mit eingeschaltetem Dashboard übernimmt dessen Rubrik „Kanäle“ diese Aufgabe.

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-installationen-schalter.webp"><img width="900" alt="Kanal-Schnellschalter" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-installationen-schalter.webp" /></a>

---

## Baupläne

### Bauplan-Patching in Missionstexte

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-injections-missionsdetails.webp"><img width="900" alt="Missionsdetails" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-injections-missionsdetails.webp" /></a>

Neue Fahrzeuge und Waffen bringen oft Baupläne mit, deren Vorlagen-Texte noch nicht übersetzt sind. Der SCDL baut Bauplan- und Missionsdetails automatisch in die `global.ini` ein. Die Daten stammen von scmdb.net und werden automatisch aktualisiert. Das Fenster heißt „INI-Injections“ und hat die Reiter „Baupläne importieren“, „Baupläne scannen“, „Erspielte Baupläne“, „Missionsdetails“, „Item-Werte“ und „Strings“. Eine Liste aller Baupläne zeigt zu jedem die passenden Missionen. Baupläne, die es im Spiel nicht mehr gibt, bleiben sichtbar (rot) und zählen nicht mit.

**Wie erreichen:** Läuft automatisch nach jedem Übersetzungs-Update. Manuell anstoßbar über Hauptfenster → „Baupläne" → „Neu einbauen".

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/1f26b60a-fe59-469a-a1f7-52f514fce9e6" />

### Erspielte Baupläne-Übersicht

Hält fest, welche Baupläne bereits erspielt wurden, damit deren Vorlagen-Texte nicht mehr als „fehlend" markiert werden. Lässt sich ansehen, durchsuchen und von Hand anpassen.

**Wie erreichen:** Hauptfenster → „Baupläne" → Reiter „Erledigt".

### Erspielte Baupläne aus der Game.log einlesen

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-injections-bauplaene-scannen.webp"><img width="900" alt="Baupläne scannen" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-injections-bauplaene-scannen.webp" /></a>

Scannt die `Game.log` nach Hinweisen auf erspielte Baupläne und trägt sie automatisch in die Erledigt-Liste ein, auch als Live-Mitschnitt während des Spielens.

**Wie erreichen:** Automatisch im Hintergrund, solange Star Citizen läuft. Manueller Scan über „Baupläne" → „Log durchsuchen".

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/a657a098-846f-4fda-89b2-394e8c1162a6" />

### Erspielte Baupläne-Datei sichern und wiederherstellen

Die Erledigt-Liste lässt sich exportieren, importieren oder zurücksetzen, ohne den restlichen Bauplan-Fortschritt zu verlieren.

**Wie erreichen:** „Baupläne" → Reiter „Erledigt" → Menü „Sichern/Importieren".

---

## Strings und Item-Werte

### Waffen- und Komponenten-Texte

Ergänzt StarStrings-Texte für Waffen, Schilde und weitere Komponenten um die deutsche Übersetzung, aufgeteilt in vier Kategorien.

**Wie erreichen:** Läuft automatisch mit dem Übersetzungs-Update. Einstellung im Fenster „INI-Injections“ → Reiter „Strings“.

### Item-Werte in Beschreibungen

Trägt echte Zahlenwerte (Schaden, Reichweite usw.) aus den Item-Stats-Daten in die deutschen Item-Beschreibungen ein, statt Platzhaltertexte stehen zu lassen.

**Wie erreichen:** Automatisch aktiv, abschaltbar im Fenster „INI-Injections“ → Reiter „Item-Werte“.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/4bd4abea-1b35-4aa5-a208-21e0bbe3f8a0" />

---

## Hintergrund-Updates

### Automatischer Update-Takt

Prüft in einem festen Takt im Hintergrund, ob eine neue Übersetzung oder neue Baupläne vorliegen, und installiert sie leise, ohne das laufende Spiel zu unterbrechen. Die Kataloge (Baupläne, Schiffe, Preise, Signaturen) kommen im selben Takt, nie in einem eigenen.

**Wie erreichen:** Läuft automatisch, keine Interaktion nötig. Takt und Umfang stellst du unter Einstellungen → „Programm-Optionen“ ein („Im Hintergrund nachsehen“, „Nach jedem Spielende“).

### Rückzug bei Serverausfall

Ist der Übersetzungsserver nicht erreichbar, meldet der Launcher das klar und arbeitet mit dem zuletzt bekannten Stand weiter, statt Fehler zu häufen.

**Wie erreichen:** Erscheint automatisch als Hinweisbanner, sobald ein Ausfall erkannt wird.

### Update nach Spielende

Erkennt automatisch, wenn Star Citizen beendet wurde, und holt dann liegen gebliebene Updates nach.

**Wie erreichen:** Automatisch, basiert auf der Prozess-Überwachung.

### Launcher-Selbstupdate

Der Launcher aktualisiert sich selbst über GitHub Releases, inklusive Prüfsummen-Abgleich vor der Installation.

**Wie erreichen:** Automatisch beim Start. Unter Einstellungen → „Programm-Optionen“ → „SCDL-Updates“ wählst du, ob der SCDL fragt oder still installiert. Scheiterte eine Version schon einmal, fragt er immer.

---

## Profil-Backup

### ZIP-Sicherung der Nutzerdaten

Sichert je Kanal als ZIP-Archiv, was du ankreuzt: Tastenbelegung und Profile, Spieleinstellungen (Grafik, Audio), `GraphicsSettings.json`, `user.cfg` und Charakter-Vorlagen. Dazu SCDL-Daten: Einstellungen, Dashboard, erspielte Baupläne, Spielstatistiken, Hangar, Sprachliste und Startprogramme. Ältere Stände rotieren automatisch. Der PC-Check nutzt das Profil-Backup als Sicherung vor jeder Änderung.

**Wie erreichen:** Hauptfenster → Reiter „Profil-Backup" → geführter Ablauf: Profil wählen → Auswahl, was gesichert wird → Sicherung erstellen.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/9ebe50b4-deae-4888-8836-96f3934619b1" />

### Wiederherstellung

Spielt eine vorhandene Sicherung zurück, ohne danach dazugekommene Dateien zu verlieren oder die Sicherung selbst zu überschreiben. Vor jeder Wiederherstellung legt der SCDL einen Sicherheitsstand an. Ohne ihn wird nichts zurückgespielt.

**Wie erreichen:** Reiter „Profil-Backup" → Sicherung auswählen → „Wiederherstellen".

Wurde eine Sicherung importiert, legt der Launcher enthaltene Skripte nicht an ihren Platz, sondern in einen eigenen Ordner zur Prüfung. Skripte aus fremden Sicherungen könnten beliebigen Code ausführen.

---

## Spielstatistik

### Auswertung aus der Game.log

Liest die Logdateien aus und zeigt Spielzeit je Sitzung, erspielte Baupläne und weitere Kennzahlen, ohne dass Star Citizen selbst dafür laufen muss. Den Scan startest du selbst, auf Wunsch wertet der SCDL neue Logs automatisch aus. Reiter: Auswertung, Statistik, Log-Auswertung, Kontobewegungen, Schiffe und Ausrüstung, Missionen (Art, Party, gescheiterte Ziele), Zonen und Gebiete, Quantenreisen, Verletzungen und Stabilität. Kontostand und Kontobewegungen brauchen das Add-on SC-Telemetrie.

**Wie erreichen:** Titelleisten-Symbol „Spielstatistik“ (oder Seitennavigation).

### Export der Statistik

Die gesammelten Daten lassen sich exportieren, etwa für eigene Auswertungen.

**Wie erreichen:** Fenster „Spielstatistik“ → „Exportieren“.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/65211b5c-ebc5-44a0-9dd2-9125c35011b2" />

---

## Statistiken

### Patches, Wartungen und Störungen

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-einstellungen-statistiken.webp"><img width="900" alt="Statistiken" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-einstellungen-statistiken.webp" /></a>

Der Reiter „Statistiken“ der Einstellungen zeigt, wann es SC-Patches, Wartungen und Störungen gab, wann die Übersetzung nachzog und wann SCDL-Updates erschienen. Dazu kommen lokale Zähler (Nutzung, Meilensteine). Die Daten stammen aus der RSI-Statusseite und dem INI-Repo und kommen mit dem Katalog-Abgleich, ohne eigene Abfrage. Die „Stabilität“ in der Spielstatistik nutzt dieselben Daten.

**Wie erreichen:** Einstellungen → Reiter „Statistiken“.

---

## Problembehandlung

### Read-only Systemscan

Prüft Installation, Pfade und Konfiguration, ohne etwas zu verändern, und zeigt gefundene Probleme verständlich an.

**Wie erreichen:** Hauptfenster → Reiter „Problembehandlung" → „Scan starten".

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/8888639a-5dde-41b5-a004-f5485f5a790c" />

### Pfad-Reparatur

Behebt erkannte Pfadprobleme automatisch, sofern eindeutig möglich.

**Wie erreichen:** Nach dem Scan → „Reparieren" bei betroffenen Einträgen.

### Fehlerbericht als ZIP

Bündelt relevante Logs und Diagnosedaten in einer ZIP-Datei für den Support, ohne Zugangsdaten oder persönliche Inhalte.

**Wie erreichen:** Reiter „Problembehandlung" → „Fehlerbericht erstellen".


### Fehler melden

Öffnet ein vorausgefülltes GitHub-Issue oder den Discord. Pfade, Windows-Name und Aktivitätsprotokoll werden vorher unkenntlich gemacht. Abschicken tust du selbst.

**Wie erreichen:** Problembehandlung → „Auf GitHub melden“ oder „Discord“.

---

## SC-Einstellungen

### Grafik- und Anzeigeeinstellungen

Zeigt und ändert ausgewählte Star-Citizen-Einstellungen (Anzeige, Upscaling, Grafik) direkt aus dem Launcher, je Kanal getrennt, ohne das Spiel starten zu müssen. Gelesen und geschrieben werden `GraphicsSettings.json`, `attributes.xml` und `user.cfg`, aber nur Felder aus einer festen Liste, und jeder Wert wird vor dem Schreiben geprüft. Steht ein Wert auf dem Standard, entfernt Star Citizen den Eintrag selbst.

**Wie erreichen:** Einstellungen → Reiter „SC-Einstellungen“.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/10978bee-465a-4e22-b7ca-425fbe5066a7" />

### user.cfg-Verwaltung

Bearbeitet die `user.cfg` der Installation komfortabel über die Oberfläche.

**Wie erreichen:** Reiter „SC-Einstellungen" → „user.cfg".

---

## Startprogramme

### Eigene Programme mitstarten

Das Add-on „Startprogramme“ startet festgelegte Programme oder Skripte automatisch beim RSI-Launcher- oder Star-Citizen-Start, etwa Voice-Tools oder Overlays (`.exe`, `.bat`, `.cmd`, `.ps1`, `.py`). Fenstermodus und Wartezeit lassen sich je Eintrag festlegen, ein Probelauf startet einen Eintrag sofort. Skripte können ihre Einstellungen im Dateikopf beschreiben, der SCDL zeigt dafür Eingaben und übergibt die Werte beim Start. Aus per Vorgabe, Opt-in erforderlich. Anleitung: [startup-programs/startprogramme.md](startup-programs/startprogramme.md).

**Wie erreichen:** Einstellungen → „Module / Add-Ons“ → Add-on „Startprogramme“ installieren und einschalten, danach Reiter „Startprogramme“ → Eintrag hinzufügen.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/97ec9a79-0d30-45ae-adfd-62ca32977bba" />

---

## Cache Cleaner

### Shader-Cache leeren

Löscht veraltete oder alle Shader-Caches von Star Citizen mit einem Klick, auf Wunsch auch die Caches von NVIDIA, AMD und DirectX. Hilft bei Grafikfehlern nach Updates.

**Wie erreichen:** Cache-Cleaner-Knopf in der Titelleiste, Dashboard-Kachel „Cache" oder Tray → „Cache bereinigen". Öffnet ein Modal im Hauptfenster.

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/00d68527-422e-4ba6-8dd8-5522a8433062" />

---

## Systeminfo

### Systemdaten auf einen Blick

Zeigt relevante Systeminformationen (Hardware, Treiber, Pfade, Leistungswerte aus der `Game.log`) übersichtlich an, hilfreich für Fehlerberichte. Als Bericht exportierbar. Von hier aus startet auch der PC-Check („Für Star Citizen optimieren“).

**Wie erreichen:** Titelleiste → Symbol „Systeminfo" (oder Klick auf die Grafik- bzw. Leistungskachel im Dashboard).

<img width="1254" height="776" alt="image" src="https://github.com/user-attachments/assets/08f9f9c7-64a3-422f-b38b-d07188b33e5b" />

---

## Overlay

### Live-Leiste über dem Spiel (Beta)

<img width="807" height="413" alt="overlay" src="https://github.com/user-attachments/assets/efb22b50-26ec-4ded-ab3e-2d2c569168c0" />

Das Add-on „Overlay“ zeigt eine kleine Leiste, immer im Vordergrund. Du wählst die Elemente: Zone und Standort, Schiff und Fortbewegung, Mission mit Anzahl aktiver Missionen, Gruppe, Server (nur bei laufendem Star Citizen), Spielzeit, Rechtsgebiet, Quantum, letzter Bauplan und die letzten Ereignisse live aus der `Game.log`. Mit dem Add-on SC-Telemetrie kommen Kontostand und weitere Werte dazu, etwa Gesundheit, Sauerstoff, Geschwindigkeit, Höhe, G-Last, Schilde und Hülle.

Der Scan-Modus liest die Signatur (RS-Wert) und den Missionstext per Tastenkürzel oder Controller-Button und zeigt, was dahinter steckt, etwa Gestein samt Anzahl. Dafür liest ein kleines Hilfsprogramm (`scdl-helfer.exe`) den Bildschirm. Virenscanner können es sperren, der SCDL meldet das dann. Position, Deckkraft und angezeigte Werte sind einstellbar, die Reihenfolge der Elemente lässt sich per Ziehen ändern. Die Suche (Strg + S) funktioniert auch im Overlay. Sichtbar nur, wenn Star Citizen im Fenster- oder randlosen Modus läuft.

**Wie erreichen:** Einstellungen → „Module / Add-Ons“ → Add-on „Overlay“ installieren und einschalten (standardmäßig aus), danach Titelleisten-Symbol „Overlay einrichten“. Per Fernsteuerung: `--do=overlay`, `--do=scan`.

---

## SC-Telemetrie

### Live-Werte aus dem Spiel (Beta)

<img width="1507" height="906" alt="SC-Telemetrie: Live-Karten" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-sc-telemetrie-live-karten.webp" />

Das Add-on „SC-Telemetrie“ liest die Telemetrie-Schnittstelle, die Star Citizen selbst auf deinem PC bereitstellt (nur lokal, `127.0.0.1`), und zeigt die Werte laufend an: Charakter (Gesundheit, Sauerstoff, Hunger, Durst, Körpertemperatur, Herzfrequenz, Umgebung), Schiff (Fahrwerk, VTOL, Licht, Geschwindigkeit, Höhe, Kurs, G-Kraft, Treibstoff, Boost), Systeme (Strom, Warnungen, Flugassistenten, Türen) und Waffen (Waffengruppe, Bereitschaft, Gegenmaßnahmen). Spieldateien und Spielspeicher bleiben unberührt, nichts geht ins Internet. Kontostand und Schiff liefert SC-Telemetrie auch an Overlay und Spielstatistik.

- **Live-Karten:** Karten in den Reitern Zu Fuß, Vehikel, Waffen und Technisches, wahlweise groß oder als Mini-Karten. Liefert das Spiel einen Wert gerade nicht, etwa außerhalb des Schiffs, bleibt die Karte leer.
- **Presets:** beliebig viele Anordnungen des Overlays anlegen, duplizieren, exportieren und importieren. Ein an ein Schiff gebundenes Preset erscheint von selbst, sobald du einsteigst.
- **PID-Menü:** Wabenmenü über dem Spiel für Befehle, die du selbst auf feste Plätze legst, auf einem Bildschirm deiner Wahl.
- **Hinweise zu Ereignissen:** meldet unter anderem neue Missionsziele, erledigte Missionen, CrimeStat-Änderungen und betretene Orte.
- **Spieloptionen:** Abstand zwischen zwei Telemetrie-Frames und die Debug-Statistik des Spiels, gespeichert in der `user.cfg`.
- **Overlay:** Karten je Kategorie frei auf einem Abbild deines Bildschirms platzieren, sie rasten an Rändern und aneinander ein. Größe, Abstand, Deckkraft, Farben und Rahmen sind einstellbar. Das Overlay nimmt dem Spiel nie den Fokus, Klicks gehen durch. Mit „Vorschau“ auch ohne laufendes Spiel einrichten.
- **Tablet oder Telefon:** die Werte im Browser eines Geräts im Heimnetz ansehen, verbunden per QR-Code und Zugangsschlüssel, nur zum Ansehen. Aus per Vorgabe.
- **Aktionen:** eine feste, kurze Liste von Schiffsbefehlen auslösen, etwa Licht, Fahrwerk, VTOL, Ping oder Sternenkarte. Aus per Vorgabe, kritische Befehle sind nicht dabei.
- **Diagnose und Hilfe:** zeigt, ob die Telemetrie im Spiel eingeschaltet ist und Daten ankommen, und führt durch die häufigsten Ursachen. Die nötige Zeile in der `user.cfg` trägt der Launcher selbst ein.

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-sc-telemetrie-overlay.webp"><img width="900" alt="SC-Telemetrie: Overlay" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-sc-telemetrie-overlay.webp" /></a>

**Wie erreichen:** Einstellungen → „Module / Add-Ons“ → SC-Telemetrie installieren (standardmäßig aus), danach Titelleisten-Symbol „SC-Telemetrie“. Aktionen per Fernsteuerung: `--do=sc:<aktion>`.

### Eigene App „SC Telemetry“ (Beta)

Dieselbe Telemetrie gibt es auch als eigenständiges Programm, ohne den SCDL: mit Übersicht der Karten, Overlay und Tablet-Seite, wahlweise mit Start bei der Anmeldung im Tray. Die App hat ein eigenes Setup und aktualisiert sich selbst (Prüfsumme Pflicht, nur über `rjcncpt/scdl-releases`). Zeigt der SCDL gerade das Overlay, sperrt die App ihre Vorschau, damit nie zwei Overlays laufen.

**Wie erreichen:** Setup `sc-telemetrie_setup.exe` von der [Release-Seite](https://github.com/rjcncpt/scdl-releases/releases/latest).

Außerdem schreibt SC-Telemetrie auf Wunsch eine Zustandsdatei, die Geräte-Plugins (Loupedeck, Stream Deck) lesen.

---

## Achsen & Kurven und Tastenbelegung

### Achsen, Kurven und Fehleranalyse (Alpha)

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-achsen-kurven.webp"><img width="900" alt="Achsen & Kurven" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-achsen-kurven.webp" /></a>

Das Add-on „Achsen & Kurven“ stellt Totzone, Empfindlichkeit und Antwortkurven von Joysticks und Gamepads ein und zeigt Modifier-Übersichten aus der `actionmaps.xml`. Vor jedem Schreiben entsteht eine Sicherung. Läuft Star Citizen, warnt der Launcher. Eine Fehleranalyse misst Rauschen, Drift und hängende Tasten und erzeugt einen anonymisierten Bericht (Kopie für Discord oder ZIP).

**Wie erreichen:** Einstellungen → „Module / Add-Ons“ → „Achsen & Kurven“ installieren (standardmäßig aus).

### Tastenbelegung (Alpha)

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-tastaturkarte.webp"><img width="900" alt="Tastaturkarte" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-tastaturkarte.webp" /></a>

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-tastenbelegung.webp"><img width="900" alt="Tastenbelegung" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-tastenbelegung.webp" /></a>

Das Add-on „Tastenbelegung“ (braucht das Add-on „Achsen & Kurven“) öffnet ein eigenes Fenster zum Ändern der Tastenbelegung per Tastendruck, inklusive Modifier-Kombinationen und Halten. Es zeigt außerdem Eingabegeräte und die Joystick-Reihenfolge aus der `Game.log` und importiert auch CIGs Werkslayouts. Die **Tastaturkarte** zeigt zu jeder Taste, welche Funktionen sie im Spiel hat, mit deiner eigenen Belegung, als Fenster oder als Overlay über dem Spiel (`--do=keyboard`, auch `flight`, `foot`, `mining`).

**Wie erreichen:** Einstellungen → „Module / Add-Ons“ → „Tastenbelegung“ installieren (standardmäßig aus), danach Titelleisten-Symbol.

---

## Streamer-Modus

Verwischt persönliche Angaben: Pfade mit dem Windows-Namen, Charaktername und Standort, im Launcher und im Overlay. Ein Klick auf eine verwischte Stelle deckt sie auf, bis das Fenster den Fokus verliert.

**Wie erreichen:** Einstellungen → „Streamer-Modus".

---

## Hangar

### Eigener RSI-Hangar im SCDL

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-hangar.webp"><img width="900" alt="Hangar" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-hangar.webp" /></a>

Zeigt Vehikel, Pledges, Lackierungen, Ausrüstung und einzeln gekaufte Komponenten aus dem eigenen Hangar, mit Kennzahlen, Ausgaben je Jahr, Kaufverlauf und Steckbrief je Eintrag (Werte, Shops, Preise). Ausstattung lässt sich je Steckplatz tauschen, die Komponentenliste als HTML-Seite speichern.

Die Daten kommen aus der Browser-Erweiterung **Star Citizen Hangar Extension** von **AlyxOne** ([Chrome](https://chromewebstore.google.com/detail/star-citizen-hangar-exten/jeoidbfcbdplammndhpflojejmpkjcfm), [Edge](https://microsoftedge.microsoft.com/addons/detail/agahppbhmogalnjlaolmjbbemlcjbioe), [Firefox](https://addons.mozilla.org/firefox/addon/star-citizen-hangar-extension/)). Der SCDL ruft dein RSI-Konto nicht selbst ab, er liest nur die exportierten Dateien; alles bleibt auf deinem PC. Nur die Schiffsbilder lädt er einmal je Bild von den RSI-Medienservern und legt sie lokal ab. Preise, Shops und Steckbriefe kommen aus dem Katalog des SCDL.

**So kommt dein Hangar in den SCDL:**

1. Die Erweiterung im Browser installieren.
2. Auf robertsspaceindustries.com anmelden und „My Hangar“ öffnen.
3. In der Erweiterung beides exportieren: den Hangar als CSV und die Flotte als JSON.
4. Im SCDL den Hangar öffnen, „Mehr“ → „Daten einlesen“.
5. „Daten holen“ klicken: Der SCDL nimmt die neuesten Exporte aus deinem Downloads-Ordner. Liegen die Dateien woanders, über „Datei wählen“ einlesen.

| Datei | Inhalt |
|---|---|
| Hangar (CSV) | Alle Pledges mit Inhalt, Kaufdatum, Preis, Schmelz- und Geschenk-Status |
| Flotte (JSON) | Vehikel mit Hersteller, Rolle, Status und Versicherung |

Ein neuer Import ersetzt den bisherigen Stand der jeweiligen Datei, es entsteht nichts doppelt. Schiffe, die du im Spiel gekauft hast, stehen nicht im Export und fehlen deshalb. Alternativ lässt sich der Hangar-Export von Fleetyards einlesen (nur Vehikel, ohne Pledges, Preise und Versicherung).

Alternativ schickt die eigene Erweiterung „SC Hangar Sync“ den Hangar direkt an den SCDL, nur auf diesem Rechner.

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-hangar-import.webp"><img width="900" alt="Hangar einlesen" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-hangar-import.webp" /></a>

**Wie erreichen:** Titelleisten-Symbol „Hangar“, Daten über „Mehr“ → „Daten einlesen“.

---

## PC-Check

### Hardware prüfen und Einstellungen empfehlen (Beta)

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-pc-check.webp"><img width="900" alt="PC-Check" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-pc-check.webp" /></a>

Bewertet Hardware, Windows und die SC-Einstellungen eines Kanals und gibt Empfehlungen. Der Launcher kann Vulkan, Grafikqualität, Upscaling (DLSS oder TSR) und Bildratengrenze auf Wunsch selbst setzen, alles andere (Energieplan, Auslagerungsdatei, Treiber-Shader-Cache u. a.) kommt als Hinweis. Vor dem Übernehmen legt der SCDL eine Sicherung im Profil-Backup an, jede Änderung lässt sich rückgängig machen. Es wird nichts hochgeladen.

**Wie erreichen:** SC-Einstellungen → „PC prüfen“ oder Systeminfo → „Für Star Citizen optimieren“.

---

## Suche

### Eine Suche für alles

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-suche.webp"><img width="900" alt="Suche" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-suche.webp" /></a>

Findet Launcher-Funktionen, Einstellungen, Baupläne, Schiffe, Schiffsteile, Ausrüstung und Waren und beantwortet Fragen, etwa zu Wartung und Serverstatus. Der Rechner versteht Eingaben wie `3*32+24 scu` und rechnet SCU, cSCU und Kubikmeter um. Antwortkarten verlinken auf externe Seiten wie SPViewer, Erkul, UEX Corp und SC-Wiki. Die Ansicht wechselt zwischen eigener Seite und Popover.

**Wie erreichen:** Lupe in der Titelleiste oder Strg + S. Im Overlay öffnet dieselbe Suche über dem Spiel. Per Fernsteuerung: `--do=search`.

---

## Add-ons

### Zusätzliche Funktionen nachinstallieren

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-add-ons.webp"><img width="900" alt="Add-ons" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-add-ons.webp" /></a>

Größere Zusatzmodule sind Add-ons: Startprogramme, Achsen & Kurven, Tastenbelegung (braucht Achsen & Kurven), Overlay und SC-Telemetrie. Sie sind standardmäßig aus, lassen sich im Setup wählen oder später nachinstallieren, entfernen und auf einen neuen Stand bringen. Pakete kommen nur aus `rjcncpt/scdl-releases` und werden vor der Installation per Prüfsumme geprüft. Eine Kern-Änderung, die ein älteres Paket bricht, verlangt vorher das Add-on-Update. Alle übrigen Module (Spielstatistik, Cache Cleaner, Systeminfo, Hangar, PC-Check, Suche, Profil-Backup, Dashboard) sind im SCDL enthalten und einzeln abschaltbar.

Daneben lassen sich eigene Mods laden. Freigegebene Mods stehen im Reiter „User-Mods“.

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-user-mods.webp"><img width="900" alt="User-Mods" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-user-mods.webp" /></a>

**Wie erreichen:** Einstellungen → „Module / Add-Ons“.

---

## Barrierefreiheit

### Bedienung per Tastatur und für Screenreader

Alle Dialoge halten den Fokus und geben ihn danach zurück, Knöpfe, Dashboard-Kacheln, Kanalzeilen und Titelleisten-Symbole zeigen einen sichtbaren Fokusrahmen, Pfeiltasten bewegen den Fokus zum nächsten Bedienelement. Icon-Knöpfe haben einen Namen und einen Tooltip, der auch bei Tastaturfokus erscheint. Bei „Bewegung reduzieren“ in Windows laufen keine Animationen. Text im Launcher lässt sich markieren.

**Wie erreichen:** Die Tastaturbedienung ist immer aktiv.

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/themes/hoher-kontrast.png"><img width="900" alt="Theme Hoher Kontrast" src="https://www.sc-deutsch-launcher.de/img/screenshots/themes/hoher-kontrast.png" /></a>

---

## Was ist neu

### Release-Notizen der installierten Fassung

Zeigt die mitgelieferte Seite mit den Neuerungen dieser Version. Liegt im Programm selbst, es wird nichts aus dem Netz geladen.

**Wie erreichen:** Erscheint nach einem Update einmal von selbst; jederzeit über die Glocke in der Titelleiste.

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-was-ist-neu.webp"><img width="900" alt="Was ist neu" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-was-ist-neu.webp" /></a>

---

## Oberfläche und Fenster

### Tray-Icon mit Ampelpunkt

Zeigt den Gesamtstatus aller Kanäle direkt im Tray, auch wenn das Fenster geschlossen ist. Das Menü bietet Update, RSI Launcher öffnen, Einstellungen, Liste erspielter Baupläne, Cache Cleaner, Streamer-Modus, Launcher-Update, Discord und Beenden.

**Wie erreichen:** Immer sichtbar in der Windows-Taskleiste, sobald der Launcher läuft.

### Mehrsprachige Oberfläche

Die Launcher-Oberfläche selbst (nicht die Spielübersetzung) gibt es auf Deutsch, Englisch, Spanisch, Französisch, Italienisch und Russisch.

**Wie erreichen:** Einstellungen → „Oberflächensprache".

### Farbschema

Sieben Themes: UEE dunkel (Standard), Nordhaus, Schiefer, Vice, Graphit, Hoher Kontrast (maximale Farbkontraste) und UEE hell. Weitere Themes kann jeder per Pull Request als Datei beisteuern.

**Wie erreichen:** Einstellungen → „Erscheinungsbild".

### Navigation und Hilfen

Die Navigation liegt in der Titelleiste oder als Seitennavigation. Reihenfolge, Lage und Breite sind einstellbar. Ein Rundgang hebt Schritt für Schritt hervor, wofür die Symbole da sind. In jedem Fenster mit Spieldaten erklärt der Info-Knopf „Woher kommen die Daten?“, ob sie aus der Pipeline, aus SCMDB oder lokal aus der `Data.p4k` stammen. Warnungen erscheinen als Symbol in der Navigation, nur solange es etwas zu melden gibt, lange Vorgänge als Fortschritts-Chip in der Titelleiste.

**Wie erreichen:** Einstellungen → „Darstellung“ → „Navigation“.

### Einstellungen und Hinweise

Änderungen in den Einstellungen gelten sofort, ohne „Speichern“. Kommt ein neues Modul oder Add-on dazu, stellt ein kurzer Hinweis es vor und lässt sich direkt einschalten.

**Wie erreichen:** Einstellungen; der Hinweis erscheint von selbst.

### Fenstergröße und Skalierung

Merkt sich Fensterposition und -größe, unterstützt Zoom-Stufen für unterschiedliche Bildschirme.

**Wie erreichen:** Fenster wie gewohnt ziehen/skalieren, wird automatisch gemerkt. Zoom über Strg + Mausrad oder Einstellungen.

---

## Fernsteuerung

### Befehle für Stream Deck, Loupedeck und Co.

Jede Aktion des SCDL lässt sich von außen auslösen, mit einem Programmstart und einer Zusatzangabe: `"…\SC Desktop Launcher.exe" --do=<befehl>`. Das geht mit jeder Taste, die ein Programm starten kann (Stream Deck, Loupedeck, Touch Portal, AutoHotkey, Aufgabenplanung), ohne Plugin. Läuft der SCDL schon, nimmt er den Befehl an, sonst startet er und führt ihn aus. Beispiele:

| Befehl | Wirkung |
|---|---|
| `--do=show`, `--do=tray` | Fenster nach vorn, oder unsichtbar im Tray starten |
| `--do=update`, `--do=check`, `--do=update-rsi` | Übersetzungen aktualisieren, nur prüfen, aktualisieren und danach den RSI Launcher öffnen |
| `--do=backup` | Profil-Backup sofort |
| `--do=bp-reinject`, `--do=log-scan` | Baupläne neu einbauen, Logs nach erspielten Bauplänen durchsuchen |
| `--do=overlay`, `--do=scan`, `--do=search`, `--do=keyboard` | Overlay, Signatur-Scan, Suche, Tastaturkarte |
| `--do=streamer` | Streamer-Modus umschalten |
| `--do=sc:<aktion>` | Aktion im Spiel (nur mit SC-Telemetrie und eingeschalteten Aktionen) |
| `--do=open:<ziel>[:<reiter>]` | Bereich oder Reiter des Launchers öffnen |

Rückgabewerte für Skripte: 0 geklappt, 1 Fehler, 2 Update vorhanden (bei `check`), 3 Befehl falsch geschrieben, 4 Kanal nicht gefunden, 5 Modul aus oder Add-on fehlt, 6 SCDL läuft nicht, 7 SCDL kann gerade nicht. Alle Befehle schreibt `--do=list` aus.

**Wie erreichen:** In der Konsole, im Stream-Deck-Eintrag „System → Öffnen“ oder in der Aufgabenplanung.

---

## Kommandozeile und Diagnose

### Kommandozeilen-Modi

Der Launcher lässt sich ohne Fenster und ohne Tray-Symbol per Kommandozeile steuern, etwa aus Batch-Skripten oder der Windows-Aufgabenplanung: `--update`, `--check`, `--bp-reinject` und `--log-scan` je Kanal (`live`/`hotfix`/`ptu`/`tech-preview`/`all`), außerdem `--version` und `--export-log`. Die neuere Schreibweise `--do=…` steht im Abschnitt Fernsteuerung.

**Wie erreichen:** z. B. `"SC Desktop Launcher.exe" --update=live,hotfix` oder `"SC Desktop Launcher.exe" --check=all` in einer Konsole (der Programmordner liegt üblicherweise unter `%LOCALAPPDATA%\Programs\sc-deutsch-launcher`). Läuft der SCDL bereits, nimmt er den Befehl an, statt in dieselben Dateien zu schreiben.

### Debug Console

Mit F12 im Hauptfenster öffnet sich ein Selbsttest für System, Konfiguration, Pfade und Server-Erreichbarkeit. Hilfreich für Bug-Reports.

**Wie erreichen:** Hauptfenster → F12 → „Checks ausführen" → „Exportieren".

<a href="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-debug-console.webp"><img width="900" alt="Debug Console" src="https://www.sc-deutsch-launcher.de/img/screenshots/scdl-debug-console.webp" /></a>

### Aktivitätsprotokoll

Zeigt ein laufendes Protokoll der Launcher-Aktivitäten zur Fehlersuche.

**Wie erreichen:** Debug-Fenster öffnen (siehe Problembehandlung / Support-Hinweise).

---

© 2026 [rjcncpt](https://rjcncpt.de)
