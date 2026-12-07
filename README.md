# District Cafe Photobooth — update files

The photobooth's **Check for updates** button reads `latest.json` and downloads the file it names from `updates/`.

Every update file is signed. The photobooth refuses any file that is not signed by its own build key, so files added here by anyone else are ignored.

This repository holds program files only. It contains no customer photos, passwords or settings.
