# MediaGrabber updates

This repository holds only `update.json`, the update feed that MediaGrabber's **About → Check for updates** reads.
The extension's code is kept in a separate private repository.

**Update URL for MediaGrabber settings:**
`https://raw.githubusercontent.com/appzsw-coder/mediagrabber-updates/main/update.json`

Format: `{"latest": "x.y.z", "url": "https://…"}` (extra fields are ignored). Verify downloads with the `sha256` values.
