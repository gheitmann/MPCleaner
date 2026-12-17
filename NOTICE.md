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

1. Project files and assembly metadata target MediaPortal 1.39 and .NET Framework
   4.7.2, with `CompatibleVersion("1.39.0.0", "1.1.6.27644")`.
2. Removed the compile-time `MyFilms` reference. The My Films cleaning path reads
   `MyFilms.xml` with `MediaPortal.Profile.Settings` and parses the Ant Movie
   Catalog XML with `DataSet.ReadXml`; the person list is still built and the
   cleaning behaviour is retained.
3. Two architecture-specific builds reference the `System.Data.SQLite` version
   shipped by the matching 1.39 installation (1.0.117 x64, 1.0.118 x86).
4. New installer package built with `tools/build_template.py`, `MpeIndex` and
   `tools/package.py`; the previous source archive contained no xmp2.

MediaPortal is a trademark of its respective owners. This port is not affiliated
with or endorsed by the MediaPortal team.
