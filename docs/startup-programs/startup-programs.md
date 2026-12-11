# Startup programs

[Deutsche Fassung](startprogramme.md)

With the **Startup programs** add-on, SC Desktop Launcher (SCDL) starts your own programs and scripts together with the RSI Launcher or as soon as Star Citizen is running. That can be a voice control tool, a recorder, an overlay or a script you wrote yourself.

This guide shows how to add entries, which files run, how to write your own script, and how it can show its settings inside SCDL.

## Contents

- [Requirements](#requirements)
- [Add an entry](#add-an-entry)
  - [Fields](#fields)
  - [Which files run](#which-files-run)
  - [Limits](#limits)
- [Write your own script](#write-your-own-script)
  - [Step by step](#step-by-step)
  - [Keep in mind](#keep-in-mind)
- [Describe settings in the script](#describe-settings-in-the-script)
  - [PowerShell example](#powershell-example)
  - [Python example](#python-example)
  - [Batch example](#batch-example)
  - [Block layout](#block-layout)
  - [Allowed values](#allowed-values)
  - [How the values reach the script](#how-the-values-reach-the-script)
  - [When SCDL reads the block](#when-scdl-reads-the-block)
- [Security](#security)
- [Error messages](#error-messages)

## Requirements

- Windows 10 or 11 with SCDL
- The **Startup programs** add-on: Settings → “Modules / Add-ons” → install, switch on, save. The “Startup programs” tab appears afterwards.
- For script settings (see [below](#describe-settings-in-the-script)): add-on version 1.1.0 or newer
- For Python scripts: an installed Python (`python.exe` or `py.exe` on `PATH`). The Microsoft Store placeholder does not count.

## Add an entry

1. Settings → “Startup programs” tab → **Add entry**.
2. Under **File**, pick the program or script with “Browse”.
3. Choose **When to start** (see below).
4. **Save**.
5. Optional: **Start now** tries the saved entry right away and shows whether it keeps running or exits at once (with exit code and first error line).

A new entry is switched on. The switch at the left of the row turns it off without deleting it.

### Fields

| Field | Meaning |
|---|---|
| Name | Display name. Empty: the file name. |
| File | Full path to the program or script. |
| Arguments | Extra arguments, separated by spaces. Put parts with spaces in quotes: `--path "C:\My Folder\x.txt"`. |
| When to start | **With the RSI Launcher**: as soon as SCDL opens the RSI Launcher. **Once SC is running**: as soon as the game process runs, no matter how the game was started. **Skip the RSI Launcher**: SCDL opens this program instead of the RSI Launcher. |
| Wait | 0 to 600 seconds of delay before the start. |
| On game exit | **Close it again** ends the program and its child processes when Star Citizen exits. |
| Advanced → Interpreter | Your own program that runs the file, for example a Python from a venv or `node.exe`. Always wins. |
| Advanced → Working folder | Folder the program starts in. Empty: the folder of the file. |
| Advanced → Window | **Normal**: scripts get their own console window. **Hidden**: no window. |

### Which files run

| Extension | Started with |
|---|---|
| `.exe`, `.com` | directly |
| `.bat`, `.cmd` | `cmd.exe /c` |
| `.ps1` | `powershell.exe -NoProfile -ExecutionPolicy Bypass -File` (the script does not need a signature) |
| `.py` | the `python.exe` found (else `py.exe`) |
| `.pyw` | the `pythonw.exe` found (else `py.exe`), without a console |
| anything else | only with an interpreter set |

### Limits

- At most 20 entries.
- Paths and arguments at most 400 characters.
- If the path or arguments of a script contain one of `& | < > ^`, it starts without its own window.
- “Start now” uses the **saved** entry. Save first after a change.
- A profile backup includes the list. After a restore every entry is switched off until you switch it on again.

## Write your own script

### Step by step

1. Create a fixed folder, for example `C:\SC-Scripts`. Do not use the desktop or the downloads folder: if the file moves, SCDL can no longer find it.
2. Create a new file in a text editor (Notepad, Notepad++, VS Code) and save it with the right extension: `.ps1` (PowerShell), `.py` (Python) or `.bat` (batch). Encoding: UTF-8; for PowerShell scripts with non-ASCII characters use **UTF-8 with BOM**.
3. Test the script by hand first: double-click (`.bat`, `.py`) or in PowerShell `powershell -File C:\SC-Scripts\my-script.ps1`. If it does not run there, it will not run in SCDL either.
4. Add an entry in SCDL (see above), save, **Start now**.
5. Once the test run works, choose the trigger under **When to start**.

A first script that only records that it ran:

```powershell
# Writes one line to start.log next to the script on every start.
$log = Join-Path $PSScriptRoot 'start.log'
Add-Content -Path $log -Value "$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss') started"
```

### Keep in mind

- **Nobody is watching.** The script runs unattended, with “Hidden” even without any window. It should not ask questions (`Read-Host`, `input()`, `pause`) or wait for a key.
- **Build paths from the script.** The working folder is the script's folder unless “Advanced” says otherwise. Paths based on the script folder are safer: `$PSScriptRoot` (PowerShell), `os.path.dirname(os.path.abspath(__file__))` (Python), `%~dp0` (batch).
- **Write output to a file.** With window “Normal” the console closes when the script ends; with “Hidden” and with `.pyw` there is none. To check later what happened, write a log file next to the script.
- **Exit code:** `0` means success. If the script ends with another value, the test run shows it. The first error line (stderr) appears in the message only with window “Hidden” and for `.exe`: with “Normal” a script runs in its own console, and errors show there. If a start in the background fails, Windows shows a notification.
- **Normal rights.** The script runs with your user account, not as administrator. If a program itself asks for administrator rights, Windows asks through User Account Control. Started that way, “On game exit → Close it again” does not apply, and the test run shows no exit code.
- **Long-running or quick:** both work. If a program should end with the game, switch on “On game exit → Close it again”. Only what is still attached to the script gets closed: if the script itself ends earlier, programs it started keep running.
- **“Once SC is running”** triggers a few seconds after the game starts, as soon as SCDL sees the game process. If you need more delay, set **Wait**. If the game is already running when SCDL starts, nothing starts: only a new game start triggers it.
- **“Skip the RSI Launcher”:** SCDL does not open the RSI Launcher then. If it should open anyway, the script has to start it itself. If the file is missing, SCDL reports it and opens the RSI Launcher as usual.
- **Characters in paths and arguments:** `& | < > ^` make the script start without its own window. Use folder and file names without them.
- **Signature and execution policy** are not needed for PowerShell scripts; SCDL starts them with `-ExecutionPolicy Bypass` for this call only.

## Describe settings in the script

A script can carry a comment block in its header that describes its settings. SCDL reads this block and shows matching inputs in the entry, under the block's title: a choice list, a yes/no switch or a text field. At start it passes the chosen values to the script as arguments.

SCDL only reads the text of the file. **Nothing is run while reading.**

### PowerShell example

```powershell
# SCDL-Start 1
# Title: Overlay helper
# Option: -Mode | Choice | quiet, normal, loud | normal | Volume of the notification sound
# Option: -Minimized | YesNo | | no | Start with a small window
# Option: -ProfileName | Text | | Default | Name of the profile
# SCDL-End
param(
    [ValidateSet('quiet', 'normal', 'loud')]
    [string]$Mode = 'normal',
    [switch]$Minimized,
    [string]$ProfileName = 'Default'
)

Write-Host "Mode=$Mode Minimized=$Minimized ProfileName=$ProfileName"
```

If someone picks “loud”, switches “Minimized” on and leaves the profile at its default, SCDL starts:

```text
powershell.exe ... -File Overlay-Helper.ps1 -Mode loud -Minimized -ProfileName Default
```

### Python example

```python
# SCDL-Start 1
# Title: Log watcher
# Option: --mode | Choice | short, verbose | short | Amount of output
# Option: --silent | YesNo | | no | Do not play sounds
# SCDL-End
import argparse

p = argparse.ArgumentParser()
p.add_argument('--mode', choices=['short', 'verbose'], default='short')
p.add_argument('--silent', action='store_true')
args = p.parse_args()
print(args.mode, args.silent)
```

### Batch example

```bat
@echo off
:: SCDL-Start 1
:: Title: Start recording
:: Option: /Quality | Choice | low, high | high | Recording quality
:: Option: /Mute | YesNo | | no | Record without sound
:: SCDL-End
set "QUALITY=high"
set "MUTE=0"
:loop
if "%~1"=="" goto go
if /i "%~1"=="/Quality" (set "QUALITY=%~2" & shift)
if /i "%~1"=="/Mute" set "MUTE=1"
shift
goto loop
:go
echo Quality=%QUALITY% Mute=%MUTE%
```

### Block layout

```text
SCDL-Start 1
Title: <heading in SCDL>
Option: <argument> | <type> | <values> | <default> | <help text>
...
SCDL-End
```

- **Start and end:** `SCDL-Start 1` and `SCDL-End` (or `SCDL-Ende`). The `1` is the format version. A block with another version or without an end is ignored.
- **Position:** anywhere in the first 16 KB of the file.
- **Comment markers:** each line may start with `#`, `::` or `REM`. Inside a block comment (`<# … #>`, Python docstring) no marker is needed.
- **Case** does not matter for keywords.
- **File types:** `.ps1`, `.py`, `.pyw`, `.bat`, `.cmd`.
- **Encoding:** UTF-8 (with or without BOM) or UTF-16 LE with BOM.

| Part | Required | Rules |
|---|---|---|
| `Title:` | no | Heading above the inputs, at most 80 characters. Without a title SCDL shows “Script settings”. `Titel:` works too. |
| Argument | yes | Starts with `-` or `/`, then letters, digits, `_` or `-`, at most 40 characters. Each name only once. SCDL shows it without the `-` or `/` as the label. |
| Type | yes | `Choice` (or `Auswahl`), `YesNo` (or `JaNein`), `Text` |
| Values | only for Choice | Separated by commas, at most 20 |
| Default | no | Choice: one of the values, else the first one applies. YesNo: `yes`/`no` (also `true`/`false`, `1`/`0`, `ja`/`nein`), empty = no. Text: any allowed text. |
| Help text | no | Shown below the input (next to the switch for YesNo), at most 200 characters |

Empty fields in the middle stay in place: `-Minimized | YesNo | | no | Help`.

At most 12 options. SCDL skips lines in the block it does not understand and shows in the entry how many there were.

### Allowed values

These characters are **not** allowed in values, defaults and text inputs: `"` `&` `|` `<` `>` `^` `%`, tab and line breaks. Values are at most 200 characters long. Choice values must not contain a comma, the help text must not contain `|`.

SCDL drops a choice with a value that is not allowed. If someone types a character that is not allowed into a text field, SCDL shows a warning, and the default is used at start.

### How the values reach the script

- The values come after the arguments from the **Arguments** field, in the order of the block.
- **Choice** and **Text**: two arguments, name and value, so `-Mode loud`.
- **YesNo**: only the name (`-Minimized`), and only when “yes” is chosen. This fits `[switch]` in PowerShell and `action='store_true'` in Python.
- An empty text field leaves the argument out completely.

### When SCDL reads the block

- When you expand an entry (“Details”) and after you pick a file with “Browse”. If you typed the path by hand, the inputs appear after saving.
- **Again at every start.** If you changed the script in the meantime, the new block applies. Values for options that no longer exist are dropped. SCDL replaces values that are no longer allowed with the default.
- If you pick another file, SCDL drops the values of the old script.

The chosen values are stored with the entry in the settings and are included in a profile backup.

## Security

- SCDL only starts what you enter yourself, and only while the add-on is switched on.
- A script from an unknown source is as risky as double-clicking it. Only add what you know.
- Reading the comment block runs nothing.

## Error messages

| Message | Cause |
|---|---|
| File not found | The path is wrong, or the file was moved or deleted. |
| Not a full file path | File or interpreter is a relative path (`tools\x.exe`). Enter the full path (`C:\…`). |
| File type not supported | Unknown extension without an interpreter. Set an interpreter under “Advanced”. |
| Python is not installed | No `python.exe`/`py.exe` found. Install Python or set the interpreter. |
| Save first | “Start now” uses the saved entry. |
| Start failed | Windows could not start the program; the reason follows. Also shown when User Account Control was declined. |
| Ended without leaving an exit code | The program was ended from outside during the test run, for example by closing its window. |
| Exited right away, exit code … | The program started and ended at once. The first error line follows. Start the script with window “Normal” and look at its output. |
