# NOTICE

MPCleaner for MediaPortal 1.39 is an unofficial community port of MPCleaner.

## Original project

- Name: MPCleaner
- Source: https://github.com/m3rcury/MPCleaner
- Version: 1.1.0.16 (HEAD 8ebefe1, last push 2016-09-14)
- Author: m3rcury
- Forum: https://forum.team-mediaportal.com/threads/mpcleaner-plugin-to-delete-images-from-your-thumbs-folder-that-are-no-longer-in-use.108953
- Licence: no licence file in the repository; all rights remain with the author.

## Changes made for this port

1. `MPCleaner.vbproj`: `System.Data.SQLite` HintPath points to the MediaPortal 1.39
   program folder (1.0.117.0, x64) instead of the old x86 path; `MyFilms.dll`
   reference points to `..\External\MyFilms.dll` (the MyFilms assembly that
   LatestMediaHandler / FanartHandler also compile against) instead of the old
   program path.
2. `MPCleanerProcess.vb`: namespace import for the MyFilms XML settings helper
   corrected to `MyFilmsPlugin.Utils` (the class lives there).
3. Built against the MediaPortal 1.39 assemblies, .NET Framework 4.7.2 (from
   VB.NET .NET 4.0), AnyCPU.
4. New installer package (the repository has no xmp2): `tools/build_template.py`,
   `MpeIndex`, `tools/package.py`.

MediaPortal is a trademark of its respective owners. This port is not affiliated
with or endorsed by the MediaPortal team.
