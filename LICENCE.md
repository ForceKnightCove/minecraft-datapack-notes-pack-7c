Minecraft Datapack Notes Pack 7C — Community Edition Licence

Copyright (c) 2026 ForceKnightCove. All rights reserved.

This licence covers the "Minecraft Datapack Notes Pack 7C" repository — a gaming utility companion for Minecraft.
"Preference Pack for Minecraft — Datapack notes collection. Unofficial community project, presets and docs included".

1. What this project is

Minecraft Datapack Notes Pack 7C is a third-party companion utility designed to work alongside Minecraft. It does not modify game binaries, does not connect to official servers and does not include any copyrighted in-game assets.
Third-party resource and settings pack. Not an official Minecraft product; not approved by or associated with Mojang or Microsoft.

2. Grant of rights

Permission is granted, free of charge, to any person obtaining a copy of Minecraft Datapack Notes Pack 7C (the "Project") to use, copy, adapt and distribute it within gaming communities, provided that:

   - the original copyright notice above stays attached to every copy;
   - redistributed builds are marked as unofficial community editions;
   - no price is charged for access to the Project itself.

3. Warranty

The Project is provided "AS IS", without warranty of any kind. The authors are not liable for account actions taken by any game publisher, data loss, or any damages arising from use of the Project.

4. Trademarks

Minecraft are referenced here solely to identify compatibility. All trademarks remain the property of their respective owners.

# Installation manual — Minecraft Datapack Notes Pack 7C

> Preference Pack for Minecraft — Datapack notes collection. Unofficial community project, presets and docs included.

This is the full Minecraft installation guide for **Minecraft Datapack Notes Pack 7C**. It is an unofficial community manual: presets, checklists and documentation. It does not modify Minecraft binaries, does not ship game files, and does not connect to official Minecraft servers. Minecraft and related names belong to Mojang.



Project page: [riftbornesoftware.com/](https://riftbornesoftware.com/)

## What this manual covers

- A Minecraft setup that works on Windows 10 and Windows 11
- Every Datapack Notes feature, with how to turn it on
- Config presets you can copy by hand
- A troubleshooting section for the errors a new install actually hits
- Uninstall and update steps that do not touch the game folder

## Requirements

| Requirement | Detail |
| --- | --- |
| System | Windows 10 64-bit, Windows 11, or a current Linux desktop |
| Disk | About 100 MB free for notes, presets and logs |
| Game | A legal copy of Minecraft, installed the usual way | 
| Rights | A normal user account. Administrator is only needed if Windows blocks the folder you chose |
| Editor | Notepad, VS Code, or any text editor. No extra runtime |

## Before you install

1. Close Minecraft so a preset is not overwritten while the client is writing its own config.
2. Make a folder you control, for example `Documents\MinecraftDatapackNotesPack7C`.
3. If you already keep notes, copy them out. This Minecraft setup does not delete other files, but a backup takes a minute.
4. Read the feature list in `FEATURES.md` once, so you know which preset you actually need.

## Download

The repository is the download. Clone it or use **Code → Download ZIP** on GitHub.

```text
git clone <this-repository> minecraft-datapack-notes-pack-7c
```

If you use the ZIP, extract it with Windows Explorer. Do not run it from inside the ZIP. A Minecraft installation guide only works when the files are real files on disk.

## Install on Windows 10 and Windows 11

### Step 1 — Place the folder

Put the extracted folder somewhere stable: Documents, or a game-notes directory. Avoid `C:\Windows` and avoid a folder that Minecraft itself updates.

### Step 2 — Confirm the files

You should see `INSTALL.md` (this file), `FEATURES.md`, `guide.md`, `faq.md` and `CHANGELOG.md`. If a file is missing, the ZIP did not extract. Extract again. This is the most common Minecraft setup failure.

### Step 3 — Read the preset before you copy it

Open `guide.md`. Pick the preset closest to how you play Minecraft. Every value has a comment. Change one line, save, then check the game. That is the whole Minecraft config workflow.

### Step 4 — First launch check

Start Minecraft the normal way. Confirm your old settings are still there. These notes never write into the game directory by themselves. You copy a line only when you decide to.

### Step 5 — Optional shortcut

Right-click `INSTALL.md` → Open with → choose your editor → pin that editor. Next time the Minecraft user manual is one click away.

### Step 6 — Windows security prompt

A text file should not trigger SmartScreen. If Windows asks about a Markdown file, you opened the wrong thing. This Minecraft documentation pack has no `.exe` and no installer.

## Install on Linux

1. Extract the ZIP into your home directory.
2. Open `INSTALL.md` in any editor.
3. Follow the same preset steps. Paths use forward slashes; the Minecraft checklist itself does not change.

## Folder layout

```text
minecraft-datapack-notes-pack-7c/
├── INSTALL.md      # this Minecraft installation guide
├── FEATURES.md     # every Datapack Notes feature
├── guide.md        # day-to-day Minecraft handbook
├── faq.md          # short answers
├── CHANGELOG.md    # what changed
└── LICENCE.md      # terms
```

## Configuration reference

Presets are plain text. A typical block looks like this:

```ini
[general]
game = Minecraft
language = en
preset = default

[notes]
; Change one key at a time. Write the old value in a comment.
backup_on_edit = 1
```

| Key | Default | What it does |
| --- | --- | --- |
| game | Minecraft | Label so a shared notes folder stays obvious |
| language | en | Language of the comments in the preset |
| preset | default | Which commented example you started from |
| backup_on_edit | 1 | Reminder to duplicate a file before you edit it |

## Update

1. Read `CHANGELOG.md` before you copy anything new.
2. If you edited a preset, copy your file aside first.
3. Pull or re-download. Your Minecraft game install is not part of this update.
4. Diff your notes against the new preset and keep your lines.

## Uninstall

Delete the folder you extracted. Nothing was written into Minecraft, into AppData, or into a driver store. If you had copied a line into an official config, put the old line back yourself — the manual does not track that copy.

## Troubleshooting

### ZIP opens as a single file

You are still inside the archive. Use Extract All, then open the new folder.

### Notes look empty

GitHub's mobile view collapses tables. Open the raw file or clone the Minecraft documentation.

### Game settings changed on their own

They did not. This pack never writes the Minecraft directory. Check cloud sync for the game.

### SmartScreen warning

You launched something that is not part of this Minecraft setup. There is no executable here.

### Cannot save the preset

The folder is read-only, often because it still sits in Downloads from another user. Move it to Documents.

### Wrong language

Change `language` in the preset. The Minecraft checklist text on GitHub stays in English so search can read it.

### Two copies of the manual

Delete the older folder. Keeping one Minecraft user manual avoids editing the stale file.

### Looking for an official installer

There isn't one. Minecraft is configured in its own client. These pages only document the steps.

## Safety

Use this Minecraft handbook as notes. Do not expect it to inject, unlock, or automate Minecraft. Trademarks belong to Mojang. If a page disagrees with the current game patch, the game wins — then update the note and the changelog.

## Full procedure reference

The sections below are the long form of the Minecraft user manual. Each procedure names the Datapack Notes feature it belongs to, the file to open, and the check that tells you the step worked.

### Procedure 1 — Create a notes folder that survives reinstalls

Make `Documents\MinecraftDatapackNotesPack7C-notes`. Keep this repository there, not on the Desktop. Desktop folders get cleaned. A Minecraft setup you cannot find next month was not installed.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 2 — Snapshot the official settings first

Before you change a slider in Minecraft, write the current values into a file called `mine-before.txt`. The Minecraft installation guide cannot undo a click you made in the game client. Your snapshot can.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 3 — Read a preset without applying it

Open the feature in `FEATURES.md`. Read the comment. If you cannot explain the line out loud, do not copy it. That rule keeps a Minecraft config from becoming a pile of settings nobody remembers.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 4 — Apply one change

Copy one line into the official Minecraft menu or into your personal note. Save. Restart Minecraft only if the client says a restart is required. Then play for five minutes. One change is the whole method of this Minecraft handbook.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 5 — Name the personal copy

Save your edited note as `mine-YYYY-MM-DD.md`. Never edit the file that came from the repository. Updates to the Minecraft documentation can then replace the original without eating your copy.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 6 — Compare after a patch

When Minecraft patches, open `CHANGELOG.md` and your dated note side by side. Take a new line only when you understand it. Leave the rest. This is the Minecraft checklist for patch day.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 7 — Hand the notes to a friend

Send the dated file, not a screenshot. A screenshot of a Minecraft preset cannot be searched later. The markdown can. Tell them to follow `INSTALL.md` before they paste anything.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 8 — Record a failure

If a step in this Minecraft installation guide does not match the client, write the heading, the game version, and what you saw. That note is the issue. It is also how the Datapack Notes features stay honest.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 9 — Keep secrets out

Do not paste account names, tokens, server passwords or license keys into a Minecraft preset you might publish. The manual is public documentation. Treat every file here as if it will be read by strangers.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 10 — Remove a bad edit

Put the line from `mine-before.txt` back. Delete the dated note if it confused you. Deleting the whole repository folder uninstalls the Minecraft handbook and does not touch Minecraft.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 11 — Check the table of requirements again

If a file will not save, you are not missing a Datapack Notes feature. The folder is read-only or still inside a ZIP. Move it. The Minecraft setup has no other dependency.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 12 — Use the FAQ before opening an issue

Twelve answers in `faq.md` cover the questions that repeat: official or not, installer or not, Windows version, uninstall. An issue that repeats the FAQ does not improve the Minecraft documentation.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 13 — Link the heading, not the whole repo

When you mention a Datapack Notes feature in chat, link `FEATURES.md` and the heading. People searching for a Minecraft installation guide land on the step, which is what the headings are for.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 14 — Re-read safety once

These pages do not inject, unlock, automate or download Minecraft. If a fork of this text claims otherwise, it is not this manual.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 15 — Tag the repository the same way the text is tagged

Topics on the repository are documentation, installation-guide, user-manual, presets, config, checklist, handbook. The same words are in the headings so a search for `Minecraft presets` can match both the tag and the page.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

## Setting notes you can copy

These blocks are examples for a personal Minecraft config note. They are not applied automatically.

```ini
[video]
; Write resolution, display mode, and the one quality slider you refuse to lower. Leave a comment with the FPS you saw.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Write resolution, display mode, and the one quality slider you refuse to lower. Leave a comment with the FPS you saw. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[audio]
; Write the voice level, the music level, and whether you duck music during calls. Minecraft clients reset these on a reinstall.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Write the voice level, the music level, and whether you duck music during calls. Minecraft clients reset these on a reinstall. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[controls]
; Write the five binds you would miss. A Minecraft setup without binds is the one people re-do from memory and get wrong.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Write the five binds you would miss. A Minecraft setup without binds is the one people re-do from memory and get wrong. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[presets]
; Name the preset (`default`, `patch-day`, `second-pc`) and the date you last compared it to `FEATURES.md`.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Name the preset (`default`, `patch-day`, `second-pc`) and the date you last compared it to `FEATURES.md`. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[session]
; After you play, one line: what you changed, whether the Minecraft checklist still matches the client.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

After you play, one line: what you changed, whether the Minecraft checklist still matches the client. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

## Glossary

- **Installation guide** — The ordered steps in `INSTALL.md` for placing this Minecraft handbook on disk.
- **Feature** — One documented function of Datapack Notes: what it is, how to use it, and how to undo it.
- **Preset** — A commented example. It becomes your config only after you copy a line on purpose.
- **Handbook** — `guide.md`, the day-to-day version of the Minecraft user manual.
- **Checklist** — A list you can tick on patch day. It is not a launcher.
- **Topic / tag** — A GitHub topic such as `installation-guide` or `presets`. Tags and headings use the same words.
- **Minecraft documentation** — All of the markdown in this repository. Not the official Minecraft manual.

# Features — Minecraft Datapack Notes Pack 7C

Every function in **Minecraft Datapack Notes Pack 7C**, written out so a Minecraft player can find it from search and then actually use it. This is the Datapack Notes feature list for the community manual.



## Feature index

1. [Shader presets](#1-shader-presets)
2. [Resource pack order](#2-resource-pack-order)
3. [Datapack notes](#3-datapack-notes)
4. [Seed list](#4-seed-list)
5. [Server.properties sheet](#5-server-properties-sheet)

## 1. Shader presets

Notes for Iris or OptiFine packs: render distance, shadow quality, and a backup of options.txt.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 2. Resource pack order

How pack order works and a sample stack (UI pack above a shader-friendly pack).

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 3. Datapack notes

Where a datapack folder sits in a world save, and how to tell that it loaded.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 4. Seed list

A table for seeds you liked: biome, version, why you saved it.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 5. Server.properties sheet

Commented view-distance, difficulty and whitelist lines for a small friends server.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 6. Plain-text presets

Every preset opens in Notepad. There is no account, no launcher and no background service. A Minecraft config you can read is a config you can trust.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 7. Commented defaults

Each key has the default, the safe range, and a one-line reason. The Minecraft setup stays reversible: put the old line back.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 8. Patch-day checklist

After a Minecraft update, walk the checklist in `guide.md` before you change a preset. The changelog says what the manual changed, not what the game studio changed.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 9. Searchable headings

Headings repeat the words people type: Minecraft installation guide, Datapack Notes features, Minecraft presets, Minecraft handbook. GitHub search and Google can land on the section, not only the front page.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 10. Issue-ready notes

When something in the Minecraft documentation is wrong, open an issue with the heading name and the game version. That is enough for the next edit.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## 11. Offline use

Clone once. The whole Minecraft user manual works with no network after that.

**How to use it**

1. Open the heading in this file or in `guide.md`.
2. Copy the example that matches your Minecraft session.
3. Change one value. Write the previous value in a comment.
4. Check Minecraft. If it feels worse, paste the old line back.

## What these features are not

- Not an official Minecraft product from Mojang.
- Not a downloader, injector, or account tool.
- Not a promise that a preset from last patch still matches today's client. Read `CHANGELOG.md`.

## Tags used for this feature list

`installation-guide`, `user-manual`, `documentation`, `presets`, `config`, `checklist`, `handbook`, `community`, `shaders`, `datapacks`, `resource-pack`

## Full procedure reference

The sections below are the long form of the Minecraft user manual. Each procedure names the Datapack Notes feature it belongs to, the file to open, and the check that tells you the step worked.

### Procedure 1 — Create a notes folder that survives reinstalls

Make `Documents\MinecraftDatapackNotesPack7C-notes`. Keep this repository there, not on the Desktop. Desktop folders get cleaned. A Minecraft setup you cannot find next month was not installed.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 2 — Snapshot the official settings first

Before you change a slider in Minecraft, write the current values into a file called `mine-before.txt`. The Minecraft installation guide cannot undo a click you made in the game client. Your snapshot can.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 3 — Read a preset without applying it

Open the feature in `FEATURES.md`. Read the comment. If you cannot explain the line out loud, do not copy it. That rule keeps a Minecraft config from becoming a pile of settings nobody remembers.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 4 — Apply one change

Copy one line into the official Minecraft menu or into your personal note. Save. Restart Minecraft only if the client says a restart is required. Then play for five minutes. One change is the whole method of this Minecraft handbook.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 5 — Name the personal copy

Save your edited note as `mine-YYYY-MM-DD.md`. Never edit the file that came from the repository. Updates to the Minecraft documentation can then replace the original without eating your copy.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 6 — Compare after a patch

When Minecraft patches, open `CHANGELOG.md` and your dated note side by side. Take a new line only when you understand it. Leave the rest. This is the Minecraft checklist for patch day.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 7 — Hand the notes to a friend

Send the dated file, not a screenshot. A screenshot of a Minecraft preset cannot be searched later. The markdown can. Tell them to follow `INSTALL.md` before they paste anything.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 8 — Record a failure

If a step in this Minecraft installation guide does not match the client, write the heading, the game version, and what you saw. That note is the issue. It is also how the Datapack Notes features stay honest.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 9 — Keep secrets out

Do not paste account names, tokens, server passwords or license keys into a Minecraft preset you might publish. The manual is public documentation. Treat every file here as if it will be read by strangers.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 10 — Remove a bad edit

Put the line from `mine-before.txt` back. Delete the dated note if it confused you. Deleting the whole repository folder uninstalls the Minecraft handbook and does not touch Minecraft.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 11 — Check the table of requirements again

If a file will not save, you are not missing a Datapack Notes feature. The folder is read-only or still inside a ZIP. Move it. The Minecraft setup has no other dependency.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 12 — Use the FAQ before opening an issue

Twelve answers in `faq.md` cover the questions that repeat: official or not, installer or not, Windows version, uninstall. An issue that repeats the FAQ does not improve the Minecraft documentation.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 13 — Link the heading, not the whole repo

When you mention a Datapack Notes feature in chat, link `FEATURES.md` and the heading. People searching for a Minecraft installation guide land on the step, which is what the headings are for.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 14 — Re-read safety once

These pages do not inject, unlock, automate or download Minecraft. If a fork of this text claims otherwise, it is not this manual.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

### Procedure 15 — Tag the repository the same way the text is tagged

Topics on the repository are documentation, installation-guide, user-manual, presets, config, checklist, handbook. The same words are in the headings so a search for `Minecraft presets` can match both the tag and the page.

Done when: you can point at the file that changed and say which Minecraft setting it documents.

## Setting notes you can copy

These blocks are examples for a personal Minecraft config note. They are not applied automatically.

```ini
[video]
; Write resolution, display mode, and the one quality slider you refuse to lower. Leave a comment with the FPS you saw.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Write resolution, display mode, and the one quality slider you refuse to lower. Leave a comment with the FPS you saw. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[audio]
; Write the voice level, the music level, and whether you duck music during calls. Minecraft clients reset these on a reinstall.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Write the voice level, the music level, and whether you duck music during calls. Minecraft clients reset these on a reinstall. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[controls]
; Write the five binds you would miss. A Minecraft setup without binds is the one people re-do from memory and get wrong.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Write the five binds you would miss. A Minecraft setup without binds is the one people re-do from memory and get wrong. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[presets]
; Name the preset (`default`, `patch-day`, `second-pc`) and the date you last compared it to `FEATURES.md`.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

Name the preset (`default`, `patch-day`, `second-pc`) and the date you last compared it to `FEATURES.md`. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

```ini
[session]
; After you play, one line: what you changed, whether the Minecraft checklist still matches the client.
game = Minecraft
updated = YYYY-MM-DD
value = 
```

After you play, one line: what you changed, whether the Minecraft checklist still matches the client. This block is part of the Minecraft documentation so a second PC can be filled in without guessing.

## Glossary

- **Installation guide** — The ordered steps in `INSTALL.md` for placing this Minecraft handbook on disk.
- **Feature** — One documented function of Datapack Notes: what it is, how to use it, and how to undo it.
- **Preset** — A commented example. It becomes your config only after you copy a line on purpose.
- **Handbook** — `guide.md`, the day-to-day version of the Minecraft user manual.
- **Checklist** — A list you can tick on patch day. It is not a launcher.
- **Topic / tag** — A GitHub topic such as `installation-guide` or `presets`. Tags and headings use the same words.
- **Minecraft documentation** — All of the markdown in this repository. Not the official Minecraft manual.

# Guide — Minecraft Datapack Notes Pack 7C

Day-to-day Minecraft handbook. Install first if you have not: [INSTALL.md](INSTALL.md). The function-by-function list is [FEATURES.md](FEATURES.md).

## A normal session

1. Update Minecraft itself through the official client.
2. Open this Minecraft handbook and skim the patch-day checklist below.
3. Open the one preset you actually use. Ignore the rest.
4. Play. Write one line about what felt wrong.
5. If a note in the Minecraft documentation is stale, fix it or open an issue.

## Pick a preset

Presets are examples, not orders. For Minecraft, start with the default comments in `FEATURES.md`, then keep a personal copy named with today's date. A Minecraft config preset you have not edited is just a backup of the manual.

| If you want… | Start here |
| --- | --- |
| A first Minecraft setup | Installation manual, steps 1–4 |
| One setting explained | Features, the matching heading |
| Something broke | FAQ, then the troubleshooting list in INSTALL.md |
| What changed | CHANGELOG.md |

## Patch-day checklist

- [ ] Game version written at the top of your personal note
- [ ] Minecraft installation guide still matches the folder you have
- [ ] One preset diffed against your copy
- [ ] A five-minute Minecraft session to confirm you did not regress a setting
- [ ] Changelog line added if you publish the note back

## Worked example

You reinstalled Windows. Minecraft is installed again, and every slider is default.

1. Clone this repository into Documents.
2. Open `FEATURES.md` and find the sheet that lists your old values (video, audio, or the Datapack Notes checklist).
3. Re-enter those values in the official Minecraft menus. Do not drop random files into the game folder.
4. Save a new note with the date so the next reinstall is a copy, not a memory test.

## Sharing a correction

A useful issue has: Minecraft version, the heading you read, the line that is wrong, the line you use now. That keeps the Minecraft user manual specific instead of turning into a thread of screenshots.

## See also

- [INSTALL.md](INSTALL.md) — Minecraft installation guide
- [FEATURES.md](FEATURES.md) — Datapack Notes features
- [faq.md](faq.md) — short answers
- [CHANGELOG.md](CHANGELOG.md) — history

# FAQ — Minecraft Datapack Notes Pack 7C

Short answers about the Minecraft documentation, the Minecraft setup, and what Minecraft Datapack Notes Pack 7C does not do.

### Is this an official Minecraft product?

No. It is a fan-written Minecraft installation guide and feature list. Minecraft belongs to Mojang.

### Does Minecraft Datapack Notes Pack 7C modify game files?

No. The Minecraft handbook is markdown and commented presets. You type values into Minecraft yourself if you want them.

### Where is the installer?

There is no installer and no executable. Download the repository, open `INSTALL.md`, follow the Minecraft setup.

### Is the Minecraft user manual free?

Yes. Personal and community use is covered by `LICENCE.md`.

### Which Windows versions?

Windows 10 and Windows 11, 64-bit. Linux works for reading the same Minecraft checklist.

### How do I update the notes?

Read `CHANGELOG.md`, copy your edited preset aside, then pull. Your Minecraft install is separate.

### A preset disagrees with today's patch. What now?

The game is right. Open an issue with the Minecraft version and the heading. That is how the Datapack Notes features stay current.

### Can I use this on a second PC?

Yes. The Minecraft config notes are yours to copy. Re-enter values in the official client on the other machine.

### Why are the same phrases repeated?

Headings use the words people search: Minecraft installation guide, Datapack Notes features, Minecraft presets, Minecraft documentation. The steps under those headings are the actual manual, not a keyword list.

### What tags does the repository use?

GitHub topics cover documentation, installation-guide, user-manual, presets, config, checklist, plus the Minecraft community tags. The same words appear in the manuals so search can match them.

### Where do I report a bad step?

Open a GitHub issue. Include the file (`INSTALL.md`, `FEATURES.md`, `guide.md` or `faq.md`) and the heading.

### How do I remove it?

Delete the folder. The Minecraft setup never registered a service or wrote into the game directory.

Topics

windows, gaming, utility, desktop-app, tools, minecraft, datapack, notes, pack, shaders, datapacks, resource-pack

