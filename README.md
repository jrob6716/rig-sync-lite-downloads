# Rig Sync Lite for macOS

**Experimental beta 0.12d · macOS 14 Sonoma or later · Apple silicon only (M1 or newer)**

Compare local rigs in KEMPER Rig Manager and PROFILER Native on the same Mac. Copy missing rigs to Native and prepare files for import into Rig Manager. Both applications and their local libraries are required. Intel Macs and Windows are unsupported. macOS 14 is the minimum build target. Compatibility across OS and KEMPER versions has not been fully tested.

> **Before you install** — This build is ad-hoc signed. It has no Apple Developer ID signature or Apple notarization. Gatekeeper may block it. Leave macOS security protections enabled. If blocked, wait for a signed and notarized release.
>
> **Back up both libraries separately before syncing.** Automatic backups are off by default. Test with copies first. For now, leave Accessibility access off and import into Rig Manager manually. The optional automation can control other apps and may select the wrong destination.

## [Download Rig Sync Lite 0.12d for Mac (.zip)](https://github.com/jrob6716/rig-sync-lite-downloads/raw/refs/heads/main/RigSync-Lite-0.12d-arm64-test.zip)

Choose the link above. GitHub's green Code button downloads the whole repository. The app bundle displays version 0.12.

1. Unzip the download and open the Rig Sync Lite folder.
2. Quit any running copy of Rig Sync. Drag **RigSync.app** into **Applications**. Keep both copies if you already have another edition.
3. Open RigSync from Applications. Review **Details** before clicking **Sync**.

## What Sync does

- **Rig Manager to Native** — Reads the local Rig Manager database and adds missing rig files to Native. Save edited rigs as new versions first. Conflicting paths are skipped. Favs folders can contain additional copies to preserve membership.
- **Native to Rig Manager** — Check the staged files under Music. Import them into the matching **All Rigs → Local Library** folder in Rig Manager. Skip any replacement prompts. Recheck in Rig Sync after importing.
- **Zero missing** means no additions are planned. It does not guarantee identical folders, favorite tags, file counts or edits. Hardware, performances and effect presets are outside the scope of this utility.

Duplicate cleanup moves files out of Native after a backup. Review those files carefully. Staged rigs and backup ZIPs are unencrypted. Only restore backups you created yourself.

## Verify the download

In Terminal, run this command if you saved the ZIP in Downloads.

```sh
shasum -a 256 ~/Downloads/RigSync-Lite-0.12d-arm64-test.zip
```

Expected SHA-256 for this build is `6f0c832ced60e653acbe8e540861538aa0e37e42798c1daf5be4bdf39829468f`. This checks file integrity only.

## Feedback

Report bugs in Issues with macOS, Mac chip, both KEMPER app versions and steps to reproduce. Issues are public. Keep personal data, rigs, backups and databases private.

Independent community utility. Not affiliated with or endorsed by KEMPER. This repository contains downloads and documentation only.
