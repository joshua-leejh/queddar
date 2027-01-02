# Crumbi online music list

The Crumbi app (0.1.3+) reads `catalog.json` when the video studio opens and shows these songs next to the 5 built-in ones.
Add a song = upload its 4 files (15/20/30/60 s, .m4a) here and add one entry to `songs`.
Format and rules: see `crumb/lib/remoteMusic.ts` in the app project. When re-uploading a changed song, use a new file name (phones cache files by name).
