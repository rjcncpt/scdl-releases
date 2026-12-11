# Startprogramme

[English version](startup-programs.md)

Mit dem Add-on **Startprogramme** startet der SC Desktop Launcher (SCDL) deine eigenen Programme und Skripte zusammen mit dem RSI Launcher oder sobald Star Citizen läuft. Das kann ein Sprachsteuerungs-Tool sein, eine Aufnahme, ein Overlay oder ein selbst geschriebenes Skript.

Diese Anleitung zeigt, wie du Einträge anlegst, welche Dateien laufen, wie du ein eigenes Skript schreibst und wie es seine Einstellungen im SCDL anzeigen lässt.

## Inhalt

- [Voraussetzungen](#voraussetzungen)
- [Einen Eintrag anlegen](#einen-eintrag-anlegen)
  - [Felder](#felder)
  - [Welche Dateien laufen](#welche-dateien-laufen)
  - [Grenzen](#grenzen)
- [Ein eigenes Skript schreiben](#ein-eigenes-skript-schreiben)
  - [Schritt für Schritt](#schritt-für-schritt)
  - [Darauf achten](#darauf-achten)
- [Einstellungen im Skript beschreiben](#einstellungen-im-skript-beschreiben)
  - [Beispiel PowerShell](#beispiel-powershell)
  - [Beispiel Python](#beispiel-python)
  - [Beispiel Batch](#beispiel-batch)
  - [Aufbau des Blocks](#aufbau-des-blocks)
  - [Erlaubte Werte](#erlaubte-werte)
  - [So kommen die Werte ins Skript](#so-kommen-die-werte-ins-skript)
  - [Wann der SCDL den Block liest](#wann-der-scdl-den-block-liest)
- [Sicherheit](#sicherheit)
- [Fehlermeldungen](#fehlermeldungen)

## Voraussetzungen

- Windows 10 oder 11 mit dem SCDL
- Add-on **Startprogramme**: Einstellungen → „Module / Add-Ons“ → installieren, einschalten, speichern. Danach erscheint der Reiter „Startprogramme“.
- Für Skript-Einstellungen (siehe [unten](#einstellungen-im-skript-beschreiben)): Add-on-Version 1.1.0 oder neuer
- Für Python-Skripte: ein installiertes Python (`python.exe` oder `py.exe` im `PATH`). Der Platzhalter aus dem Microsoft Store zählt nicht.

## Einen Eintrag anlegen

1. Einstellungen → Reiter „Startprogramme“ → **Eintrag hinzufügen**.
2. Unter **Datei** über „Durchsuchen“ das Programm oder Skript wählen.
3. **Wann starten** wählen (siehe unten).
4. **Speichern**.
5. Optional: **Jetzt starten** probiert den gespeicherten Eintrag sofort aus und zeigt, ob er läuft oder gleich wieder endet (mit Rückgabewert und erster Fehlerzeile).

Ein neuer Eintrag ist eingeschaltet. Der Schalter links in der Zeile schaltet ihn aus, ohne ihn zu löschen.

### Felder

| Feld | Bedeutung |
|---|---|
| Name | Anzeigename. Leer: der Dateiname. |
| Datei | Vollständiger Pfad zum Programm oder Skript. |
| Argumente | Zusätzliche Argumente, durch Leerzeichen getrennt. Teile mit Leerzeichen in Anführungszeichen setzen: `--pfad "C:\Mein Ordner\x.txt"`. |
| Wann starten | **Mit dem RSI Launcher**: sobald der SCDL den RSI Launcher öffnet. **Sobald SC läuft**: sobald der Spielprozess läuft, egal wie das Spiel gestartet wurde. **RSI Launcher überspringen**: der SCDL öffnet statt des RSI Launchers dieses Programm. |
| Warten | 0 bis 600 Sekunden Verzögerung vor dem Start. |
| Beim Spielende | **Wieder beenden** beendet das Programm samt seinen Unterprozessen, wenn Star Citizen endet. |
| Erweitert → Interpreter | Eigenes Programm, das die Datei ausführt, zum Beispiel ein Python aus einer venv oder `node.exe`. Gewinnt immer. |
| Erweitert → Arbeitsordner | Ordner, in dem das Programm startet. Leer: der Ordner der Datei. |
| Erweitert → Fenster | **Normal**: Skripte bekommen ein eigenes Konsolenfenster. **Versteckt**: ohne Fenster. |

### Welche Dateien laufen

| Endung | Gestartet mit |
|---|---|
| `.exe`, `.com` | direkt |
| `.bat`, `.cmd` | `cmd.exe /c` |
| `.ps1` | `powershell.exe -NoProfile -ExecutionPolicy Bypass -File` (das Skript braucht keine Signatur) |
| `.py` | gefundenes `python.exe` (sonst `py.exe`) |
| `.pyw` | gefundenes `pythonw.exe` (sonst `py.exe`), ohne Konsole |
| alles andere | nur mit eingetragenem Interpreter |

### Grenzen

- Höchstens 20 Einträge.
- Pfade und Argumente höchstens 400 Zeichen.
- Enthalten Pfad oder Argumente eines Skripts eines der Zeichen `& | < > ^`, startet es ohne eigenes Fenster.
- „Jetzt starten“ nimmt den **gespeicherten** Stand. Nach einer Änderung erst speichern.
- Ein Profil-Backup nimmt die Liste mit. Nach dem Wiederherstellen ist jeder Eintrag ausgeschaltet, bis du ihn wieder einschaltest.

## Ein eigenes Skript schreiben

### Schritt für Schritt

1. Einen festen Ordner anlegen, zum Beispiel `C:\SC-Skripte`. Nicht auf den Desktop oder in den Download-Ordner legen: wird die Datei verschoben, findet der SCDL sie nicht mehr.
2. In einem Texteditor (Editor, Notepad++, VS Code) eine neue Datei anlegen und mit passender Endung speichern: `.ps1` (PowerShell), `.py` (Python) oder `.bat` (Batch). Kodierung: UTF-8, bei PowerShell-Skripten mit Umlauten **UTF-8 mit BOM**.
3. Das Skript zuerst von Hand testen: Doppelklick (`.bat`, `.py`) oder in PowerShell `powershell -File C:\SC-Skripte\mein-skript.ps1`. Läuft es dort nicht, läuft es im SCDL auch nicht.
4. Im SCDL einen Eintrag anlegen (siehe oben), speichern, **Jetzt starten**.
5. Klappt der Probelauf, den passenden Auslöser unter **Wann starten** wählen.

Ein erstes Skript, das nur festhält, dass es gelaufen ist:

```powershell
# Schreibt bei jedem Start eine Zeile in start.log neben dem Skript.
$log = Join-Path $PSScriptRoot 'start.log'
Add-Content -Path $log -Value "$(Get-Date -Format 'dd.MM.yyyy HH:mm:ss') gestartet"
```

### Darauf achten

- **Kein Mensch schaut zu.** Das Skript läuft unbeaufsichtigt, mit „Versteckt“ sogar ganz ohne Fenster. Es sollte keine Fragen stellen (`Read-Host`, `input()`, `pause`) und nicht auf eine Taste warten.
- **Pfade vom Skript aus bilden.** Der Arbeitsordner ist der Ordner des Skripts, solange unter „Erweitert“ nichts anderes steht. Sicherer sind Pfade über den Skriptordner: `$PSScriptRoot` (PowerShell), `os.path.dirname(os.path.abspath(__file__))` (Python), `%~dp0` (Batch).
- **Ausgaben in eine Datei schreiben.** Mit Fenster „Normal“ schließt sich die Konsole am Ende des Skripts, mit „Versteckt“ und bei `.pyw` gibt es keine. Wer später nachsehen will, was passiert ist, schreibt eine Logdatei neben das Skript.
- **Rückgabewert:** `0` heißt Erfolg. Endet das Skript mit einem anderen Wert, zeigt der Probelauf ihn an. Die erste Fehlerzeile (stderr) erscheint nur mit Fenster „Versteckt“ und bei `.exe` in der Meldung: Mit „Normal“ läuft ein Skript in einer eigenen Konsole, Fehler stehen dann dort. Scheitert ein Start im Hintergrund, meldet Windows das.
- **Normale Rechte.** Das Skript läuft mit deinem Benutzerkonto, nicht als Administrator. Verlangt ein Programm selbst Administratorrechte, fragt Windows per Benutzerkontensteuerung nach. So gestartet greift „Beim Spielende → Wieder beenden“ nicht, und der Probelauf zeigt keinen Rückgabewert.
- **Lange laufen oder schnell fertig:** Beides geht. Soll ein Programm mit dem Spiel wieder enden, „Beim Spielende → Wieder beenden“ einschalten. Beendet wird nur, was dann noch am Skript hängt: Endet das Skript selbst früher, laufen Programme weiter, die es gestartet hat.
- **„Sobald SC läuft“** greift einige Sekunden nach dem Spielstart, sobald der SCDL den Spielprozess sieht. Wer mehr Abstand braucht, stellt **Warten** ein. Läuft das Spiel schon, wenn der SCDL startet, startet nichts: Ausgelöst wird nur ein neuer Spielstart.
- **„RSI Launcher überspringen“:** Der SCDL öffnet den RSI Launcher dann nicht. Soll er trotzdem aufgehen, muss das Skript ihn selbst starten. Fehlt die Datei, meldet der SCDL das und öffnet den RSI Launcher wie gewohnt.
- **Zeichen in Pfaden und Argumenten:** `& | < > ^` lassen das Skript ohne eigenes Fenster starten. Ordner- und Dateinamen ohne diese Zeichen wählen.
- **Signatur und Ausführungsrichtlinie** brauchen PowerShell-Skripte nicht, der SCDL startet sie mit `-ExecutionPolicy Bypass` nur für diesen Aufruf.

## Einstellungen im Skript beschreiben

Ein Skript kann im Kopf einen Kommentarblock mitbringen, der seine Einstellungen beschreibt. Der SCDL liest diesen Block und zeigt im Eintrag unter dem Titel des Blocks passende Eingaben: eine Auswahlliste, einen Ja/Nein-Schalter oder ein Textfeld. Beim Start gibt er die gewählten Werte als Argumente an das Skript.

Der SCDL liest dafür nur den Text der Datei. **Ausgeführt wird beim Einlesen nichts.**

### Beispiel PowerShell

```powershell
# SCDL-Start 1
# Titel: Overlay-Helfer
# Option: -Modus | Auswahl | leise, normal, laut | normal | Lautstärke des Hinweistons
# Option: -Minimiert | JaNein | | nein | Fenster klein starten
# Option: -Profil | Text | | Standard | Name des Profils
# SCDL-Ende
param(
    [ValidateSet('leise', 'normal', 'laut')]
    [string]$Modus = 'normal',
    [switch]$Minimiert,
    [string]$Profil = 'Standard'
)

Write-Host "Modus=$Modus Minimiert=$Minimiert Profil=$Profil"
```

Wählt jemand „laut“, schaltet „Minimiert“ ein und lässt das Profil auf der Vorgabe, startet der SCDL:

```text
powershell.exe ... -File Overlay-Helfer.ps1 -Modus laut -Minimiert -Profil Standard
```

### Beispiel Python

```python
# SCDL-Start 1
# Titel: Log-Wächter
# Option: --modus | Auswahl | kurz, ausfuehrlich | kurz | Umfang der Ausgabe
# Option: --still | JaNein | | nein | Keine Töne abspielen
# SCDL-Ende
import argparse

p = argparse.ArgumentParser()
p.add_argument('--modus', choices=['kurz', 'ausfuehrlich'], default='kurz')
p.add_argument('--still', action='store_true')
args = p.parse_args()
print(args.modus, args.still)
```

### Beispiel Batch

```bat
@echo off
:: SCDL-Start 1
:: Titel: Aufnahme starten
:: Option: /Qualitaet | Auswahl | niedrig, hoch | hoch | Aufnahmequalität
:: Option: /Leise | JaNein | | nein | Ohne Ton aufnehmen
:: SCDL-Ende
set "QUALITAET=hoch"
set "LEISE=0"
:schleife
if "%~1"=="" goto los
if /i "%~1"=="/Qualitaet" (set "QUALITAET=%~2" & shift)
if /i "%~1"=="/Leise" set "LEISE=1"
shift
goto schleife
:los
echo Qualitaet=%QUALITAET% Leise=%LEISE%
```

### Aufbau des Blocks

```text
SCDL-Start 1
Titel: <Überschrift im SCDL>
Option: <Argument> | <Art> | <Werte> | <Vorgabe> | <Hilfetext>
...
SCDL-Ende
```

- **Anfang und Ende:** `SCDL-Start 1` und `SCDL-Ende` (oder `SCDL-End`). Die `1` ist die Formatversion. Ein Block mit anderer Version oder ohne Ende wird ignoriert.
- **Ort:** irgendwo in den ersten 16 KB der Datei.
- **Kommentarzeichen:** Jede Zeile darf mit `#`, `::` oder `REM` beginnen. Innerhalb eines Blockkommentars (`<# … #>`, Python-Docstring) geht es auch ohne.
- **Groß- und Kleinschreibung** spielt bei Schlüsselwörtern keine Rolle.
- **Dateitypen:** `.ps1`, `.py`, `.pyw`, `.bat`, `.cmd`.
- **Kodierung:** UTF-8 (mit oder ohne BOM) oder UTF-16 LE mit BOM.

| Teil | Pflicht | Regeln |
|---|---|---|
| `Titel:` | nein | Überschrift über den Eingaben, höchstens 80 Zeichen. Ohne Titel steht dort „Skript-Einstellungen“. `Title:` geht auch. |
| Argument | ja | Beginnt mit `-` oder `/`, danach Buchstaben, Ziffern, `_` oder `-`, höchstens 40 Zeichen. Jeder Name nur einmal. Der SCDL zeigt ihn ohne `-` bzw. `/` als Beschriftung. |
| Art | ja | `Auswahl` (oder `Choice`), `JaNein` (oder `YesNo`), `Text` |
| Werte | nur bei Auswahl | Durch Komma getrennt, höchstens 20 |
| Vorgabe | nein | Auswahl: einer der Werte, sonst gilt der erste. JaNein: `ja`/`nein` (auch `yes`/`no`, `true`/`false`, `1`/`0`), leer = nein. Text: beliebiger erlaubter Text. |
| Hilfetext | nein | Steht unter der Eingabe (bei JaNein neben dem Schalter), höchstens 200 Zeichen |

Leere Felder in der Mitte bleiben stehen: `-Minimiert | JaNein | | nein | Hilfe`.

Höchstens 12 Optionen. Zeilen im Block, die der SCDL nicht versteht, überspringt er und zeigt im Eintrag, wie viele es waren.

### Erlaubte Werte

In Werten, Vorgaben und Texteingaben sind diese Zeichen **nicht** erlaubt: `"` `&` `|` `<` `>` `^` `%`, Tabulator und Zeilenumbruch. Werte sind höchstens 200 Zeichen lang. Auswahlwerte dürfen kein Komma enthalten, der Hilfetext kein `|`.

Eine Auswahl mit einem unerlaubten Wert verwirft der SCDL ganz. Tippt jemand ein unerlaubtes Zeichen in ein Textfeld, warnt der SCDL, und beim Start gilt die Vorgabe.

### So kommen die Werte ins Skript

- Die Werte stehen hinter den Argumenten aus dem Feld **Argumente**, in der Reihenfolge des Blocks.
- **Auswahl** und **Text**: zwei Argumente, Name und Wert, also `-Modus laut`.
- **JaNein**: nur der Name (`-Minimiert`) und nur, wenn „ja“ gewählt ist. Das passt zu `[switch]` in PowerShell und `action='store_true'` in Python.
- Ein leeres Textfeld lässt das Argument ganz weg.

### Wann der SCDL den Block liest

- Beim Aufklappen eines Eintrags („Details“) und nach der Wahl einer Datei über „Durchsuchen“. Hast du den Pfad von Hand eingetippt, erscheinen die Eingaben erst nach dem Speichern.
- **Bei jedem Start erneut.** Hast du das Skript inzwischen geändert, gilt der neue Block. Werte für Optionen, die es nicht mehr gibt, fallen weg. Werte, die nicht mehr erlaubt sind, ersetzt der SCDL durch die Vorgabe.
- Wählst du eine andere Datei, verwirft der SCDL die Werte des alten Skripts.

Die gewählten Werte stehen mit dem Eintrag in den Einstellungen und kommen auch mit einem Profil-Backup mit.

## Sicherheit

- Der SCDL startet nur, was du selbst einträgst, und nur bei eingeschaltetem Add-on.
- Ein Skript aus fremder Quelle ist genauso riskant wie ein Doppelklick darauf. Trag nur ein, was du kennst.
- Das Einlesen des Kommentarblocks führt nichts aus.

## Fehlermeldungen

| Meldung | Ursache |
|---|---|
| Datei nicht gefunden | Pfad stimmt nicht mehr, Datei wurde verschoben oder gelöscht. |
| Kein vollständiger Dateipfad | Datei oder Interpreter steht als relativer Pfad da (`tools\x.exe`). Den vollständigen Pfad angeben (`C:\…`). |
| Dateityp wird nicht unterstützt | Unbekannte Endung ohne Interpreter. Unter „Erweitert“ einen Interpreter eintragen. |
| Python ist nicht installiert | Kein `python.exe`/`py.exe` gefunden. Python installieren oder den Interpreter eintragen. |
| Erst speichern | „Jetzt starten“ nimmt den gespeicherten Eintrag. |
| Start fehlgeschlagen | Windows konnte das Programm nicht starten, der Grund steht dahinter. Auch bei abgelehnter Benutzerkontensteuerung. |
| Beendet, ohne einen Rückgabewert zu hinterlassen | Das Programm wurde im Probelauf von außen beendet, zum Beispiel durch Schließen seines Fensters. |
| Sofort wieder beendet, Rückgabewert … | Das Programm lief an und endete gleich wieder. Die erste Fehlerzeile steht dahinter. Das Skript mit dem Fenster „Normal“ starten und die Ausgabe ansehen. |
