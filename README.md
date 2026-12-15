# MPCleaner for MediaPortal 1.39

MPCleaner is a MediaPortal process plugin that cleans and maintains the
MediaPortal databases (MP-TVSeries, Moving Pictures, My Films, music, pictures
and video databases): it removes orphaned entries (persons, actors, genres, ...),
compacts the SQLite files and deletes no-longer-used images from the thumbs
folder. It runs when MediaPortal starts and has a settings form in MediaPortal
Configuration.

This repository is an **unofficial port for MediaPortal 1.39 (x86 + x64)** of
MPCleaner 1.1.0.16 (m3rcury, `github.com/m3rcury/MPCleaner`).

## Version and package

| Item | Value |
|---|---|
| Version | **1.1.1.0** (upstream source 1.1.0.16; the extension page lists 1.1.0.22) |
| Package | `dist/MPCleaner-1.1.1.0-MP139.mpe1` - 1 payload file, 106.8 KB |
| Plugin | `%Plugins%\process\MPCleaner.dll` - AnyCPU, 176.640 B, .NET Framework 4.7.2 |

MPCleaner needs `System.Data.SQLite.dll` 1.0.117 (x64) from the MediaPortal 1.39
program folder. For the x86 test client the matching x86 build of
System.Data.SQLite 1.0.117 (NuGet, stub package) and `SQLite.Interop.dll` were
used.

## Changes made for the port

- `MPCleaner.vbproj`: `System.Data.SQLite` reference -> 1.39 program folder
  (1.0.117.0, x64); `MyFilms.dll` reference -> `..\External\MyFilms.dll` (as used
  by the other 1.39 ports of the MediaPortal plug-in family).
- `MPCleanerProcess.vb`: import for the MyFilms XML settings helper corrected to
  `MyFilmsPlugin.Utils`.
- Built against the MediaPortal 1.39 assemblies, .NET Framework 4.7.2, AnyCPU.
- New installer package built with `tools/build_template.py`, `MpeIndex`,
  `tools/package.py` (the repository has no xmp2): wizard sections, version
  1.1.1.0, MediaPortal dependency 1.4.0.0 - 1.999 (warning only).

## Verification

| Check | Result |
|---|---|
| Build x64 / x86 against 1.39 | Release build, 0 errors (MSBuild, Build Tools 18) |
| Client x64 | `Plugin: '...\MPCleaner.dll' / Version: 1.1.0.16`, `Begin starting 'MPCleaner.MPCleaner.MPCleaner'`, no errors |
| Client x86 | same, no errors |
| Package install (x64) | 2 files written; plugin loads and starts from the package |

Note: the MyFilms database cleaner path uses `External\MyFilms.dll`, which is
x86-only; on the x64 client this optional path is wrapped in Try/Catch upstream
and is skipped there (the native TV-Series / Moving Pictures / SQLite cleaning
paths are unaffected).

Origin and licence: see `NOTICE.md`.
