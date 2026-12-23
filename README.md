---

# Quest Mods

Community mod list for the **Quest Mod Installer** app. This repo hosts `mods.json`, which lists all available mods anyone can install onto their Meta Quest.

## How It Works

1. Mod authors or users submit a mod entry to `mods.json` via Pull Request
2. A maintainer reviews the entry (APK link, SHA-256 hash, package name)
3. Once merged, the Quest Mod Installer app automatically picks up the new mod
4. Users download and install mods directly on their Quest headset

## Raw URL (for the Quest app)

https://raw.githubusercontent.com/MonkeChaosProductionsp/questmods/refs/heads/main/mods.json

Paste this into the **Mods Json Url** field in the Quest Mod Installer app.

## Mods.json Format

```json
{
  "mods": [
    {
      "id": "unique-mod-id",
      "name": "Mod Name",
      "version": "1.0.0",
      "packageName": "com.beatgames.beatsaber",
      "description": "A short description of what this mod does.",
      "apkUrl": "https://github.com/user/repo/releases/download/v1.0.0/mod.apk",
      "sha256": "64-character-hex-hash-of-the-apk",
      "iconUrl": "https://optional-icon-url.png",
      "addedBy": "your-github-username",
      "addedAt": "2026-12-22T00:00:00Z"
    }
  ]
}

┌─────────────┬──────────┬─────────────────────────────────────────────────────────────────┐
│    Field    │ Required │                           Description                           │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ id          │ Yes      │ Unique short ID (no spaces; used as the APK filename on Quest)  │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ name        │ Yes      │ Display name shown in the app                                   │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ version     │ Yes      │ Version string                                                  │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ packageName │ Yes      │ Android package name of the target app (used to launch the mod) │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ description │ Yes      │ Short description shown in the app UI                           │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ apkUrl      │ Yes      │ Direct download link to the .apk file                           │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ sha256      │ Yes      │ SHA-256 hash of the APK (for security verification)             │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ iconUrl     │ No       │ Optional icon image URL                                         │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ addedBy     │ No       │ GitHub username of the submitter                                │
├─────────────┼──────────┼─────────────────────────────────────────────────────────────────┤
│ addedAt     │ No       │ ISO 8601 date when added                                        │
└─────────────┴──────────┴─────────────────────────────────────────────────────────────────┘

```

How to Add a Mod

1. Fork this repository
2. Upload your mod APK to a public host (GitHub Releases works well)
3. Compute the SHA-256 hash of your APK:
   - Windows PowerShell: Get-FileHash yourmod.apk -Algorithm SHA256
   - Mac/Linux: sha256sum yourmod.apk
4. Add an entry to mods.json following the format above
5. Open a Pull Request — a maintainer will review and merge it

Security

Every APK is verified by its SHA-256 hash before installation. Only submit mods you created or have permission to distribute. Do not submit copyrighted material you don't own, malicious code, or exploits.

Questions?

Open an Issue in this repository.

---
