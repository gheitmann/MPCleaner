# MPCleaner for MediaPortal 1.39

## Original project

- Original repository: https://github.com/m3rcury/MPCleaner
- Original author(s): m3rcury
- Licence: No licence file in the repository; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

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
| Version | **1.1.2.0** |
| Package | `dist/MPCleaner-1.1.2.0-MP139.mpe1` - 2 architecture payload entries |
| Plugin | `%Plugins%\Process\MPCleaner.dll` (x64 build selected on x64, x86 build on x86) |

The package carries two builds of the plugin. MediaPortal 1.39 ships
`System.Data.SQLite` 1.0.117 on x64 and 1.0.118 on x86, so each build references
the assembly version of its target installation. MpeCore chooses the file by
process bitness (`PlatformTarget_x64` / `PlatformTarget_x86` file conditions).

## Changes made for the port

- Rebuilt against the MediaPortal 1.39 assemblies, .NET Framework 4.7.2, with
  `CompatibleVersion("1.39.0.0", "1.1.6.27644")`.
- Removed the compile-time `MyFilms` assembly reference. The My Films cleaning
  path reads `MyFilms.xml` through `MediaPortal.Profile.Settings` and parses the
  configured Ant Movie Catalog XML with `DataSet.ReadXml`, so the feature remains
  available without a fixed dependency on a specific MyFilms assembly.
- Architecture-specific builds: x64 references `System.Data.SQLite` 1.0.117,
  x86 references 1.0.118. Both are located through the `MpBaseDir` MSBuild
  property; `_other/%Plugins%/Process/MPCleaner-x64.dll` and `MPCleaner-x86.dll`
  are packaged for `%Plugins%\Process\MPCleaner.dll`.
- New installer package built with `tools/build_template.py`, `MpeIndex`,
  `tools/package.py` (the repository has no xmp2): wizard sections, version
  1.1.2.0, MediaPortal dependency 1.4.0.0 - 1.999 (warning only),
  `Force to uninstall on update` = `no`.

## Build and package

Build the two variants against the 1.39 client folders:

```powershell
MSBuild .\MPCleaner\MPCleaner\MPCleaner.vbproj /t:Rebuild /p:Configuration=Release /p:Platform=x64 `
  /p:MpBaseDir="C:\Program Files\Team MediaPortal\MediaPortal" `
  /p:TargetFrameworkRootPath="<Microsoft.NETFramework.ReferenceAssemblies.net472>\build\"
MSBuild .\MPCleaner\MPCleaner\MPCleaner.vbproj /t:Rebuild /p:Configuration=Release /p:Platform=x86 `
  /p:MpBaseDir="<1.39 x86 client folder>" `
  /p:TargetFrameworkRootPath="<Microsoft.NETFramework.ReferenceAssemblies.net472>\build\"
```

Copy the outputs to `_other/%Plugins%/Process/MPCleaner-x64.dll` and
`MPCleaner-x86.dll`, then generate the package description and archive:

```powershell
python tools/build_template.py
.\_incoming\mpe\MpeIndex.exe packaging/template.xml packaging/indexed.xml
python tools/package.py
```

## Verification

| Check | Result |
|---|---|
| Preflight, clean 1.39 x64 and x86 baseline | PASS, 1 payload file per target, 0 errors |
| Client x64 | plugin DLL loaded and process plugin started, 0 log errors |
| Client x86 | plugin DLL loaded and process plugin started |
| Functional fixture | PASS x64 and x86: Pictures thumb cleanup deletes an unreferenced thumb, log counter 41, 0 package errors |

Origin and licence: see `NOTICE.md`.
