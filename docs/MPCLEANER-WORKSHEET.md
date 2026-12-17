# MPCleaner 1.1.0.16 - Port Worksheet (MediaPortal 1.39)

## Source

| | |
|---|---|
| Repo | `github.com/m3rcury/MPCleaner`, HEAD `8ebefe1`, last push 2016-09-14 |
| Language | VB.NET process plugin (`IPlugin`, `ISetupForm`, `IShowPlugin`) with WinForms configuration form |
| Version | 1.1.0.16 (extension page lists 1.1.0.22) |
| Installer | none in the repository (only `MPCleaner_update.xml`) |

## Build issues and fixes

1. `System.Data.SQLite.dll` hint path pointed to the old x86 installation. The
   reference now resolves through `MpBaseDir`; 1.39 x64 ships SQLite 1.0.117 and
   1.39 x86 ships 1.0.118, so separate x64 and x86 plugin builds are packaged.
2. `MyFilms.dll` hint path pointed to an old `plugins\Windows\MyFilms.dll`. The
   reference was removed; `MyFilms.xml` and the Ant Movie Catalog XML are read
   directly with `MediaPortal.Profile.Settings` and `DataSet.ReadXml`.
3. `Imports MyFilmsPlugin.MyFilms.Utils` was corrected in an earlier revision;
   the namespace is no longer imported after the reference removal.
4. `CompatibleVersion` updated from 1.3.100.0 to 1.39.0.0 (minimum 1.1.6.27644).
5. Both Release|x64 and Release|x86 builds compile with MSBuild against the
   matching 1.39 client folder and .NET Framework 4.7.2 reference assemblies.

## Client runs

| Run | Result |
|---|---|
| x64 (1.39 x64 baseline, SQLite 1.0.117) | `MPCleaner.dll` loaded, `Begin starting 'MPCleaner.MPCleaner.MPCleaner'`, 0 log errors |
| x86 (1.39 x86 baseline, SQLite 1.0.118) | `MPCleaner.dll` loaded, process plugin started; only the baseline's x86 FilterChecker/SQLiteClient messages |

## Package

Generated with `tools/build_template.py` (wizard sections from the MultiShortcut
package), `MpeIndex installable=2`, `package.py` -> 2 payload entries for
`%Plugins%\Process\MPCleaner.dll`, 216.257 bytes, SHA-256
`5525804c03bf462100e37da67e6315c4dd659b7b0601b2fb4ca616c4c2e42788`.
Clean x64+x86 preflight: PASS.
