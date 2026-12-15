# MPCleaner 1.1.0.16 — Port-Worksheet (MediaPortal 1.39)

## Quelle

| | |
|---|---|
| Repo | `github.com/m3rcury/MPCleaner`, HEAD `8ebefe1`, letzter Push 2016-09-14 |
| Sprache | VB.NET, Prozess-Plugin (`IPlugin`, `ISetupForm`, `IShowPlugin`) + WinForms-Konfigform |
| Version | 1.1.0.16 (Extension-Seite nennt 1.1.0.22) |
| Installer | keiner im Repo (nur `MPCleaner_update.xml`) |

## Buildhuerden und Fixes

1. `System.Data.SQLite.dll`-HintPath zeigte auf `C:\Program Files (x86)\...` -> auf 1.39-Programmordner `C:\Program Files\Team MediaPortal\MediaPortal\System.Data.SQLite.dll` (1.0.117.0 x64) umgebogen.
2. `MyFilms.dll`-HintPath zeigte auf altes `plugins\Windows\MyFilms.dll` -> `..\External\MyFilms.dll` (x86-Assembly aus dem LatestMediaHandler-Repo), Kopie im Repo.
3. `Imports MyFilmsPlugin.MyFilms.Utils` -> `MyFilmsPlugin.Utils` (XmlSettings liegt in diesem Namespace).
4. `build_plugin.py ... x64/x86 AnyCPU`: 0 Fehler; `MPCleaner.dll` AnyCPU, 176.640 B.

## Laufzeittests

| Lauf | Ergebnis |
|---|---|
| x64 (mit System.Data.SQLite 1.0.117 x64 aus der MP-Installation) | `Plugin: '...\MPCleaner.dll' / Version: 1.1.0.16`, `Begin starting 'MPCleaner.MPCleaner.MPCleaner'`, keine Fehler |
| x86 (mit System.Data.SQLite 1.0.117 x86 + SQLite.Interop.dll x86 aus NuGet `Stub.System.Data.SQLite.Core.NetFramework`) | dito, keine Fehler |
| x64 mit Paket | 2 Dateien geschrieben, Plugin laedt/startet aus dem Paket |

Hinweis: Der MyFilms-Pfad nutzt die x86-only `External\MyFilms.dll`; auf x64 ist der Aufruf upstream in Try/Catch und wird uebersprungen.

## Paket

Eigenes Template (`tools/build_template.py`, Wizard-Sections aus dem MultiShortcut-Paket),
`MpeIndex installable=1`, `package.py` -> 1 Datei, 109.384 B, SHA-256
`950a0558f80a3c55901e60a8678280eecca5011016c3833c64ab95bb33f8b984`.
