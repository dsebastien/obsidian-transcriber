# Changelog

All notable changes to this project will be documented in this file.

## [2.2.1](https://github.com/dsebastien/obsidian-transcriber/compare/2.2.0...2.2.1) (2026-12-15)

### Fixed

- Lists keep their bullets when you export a note to PDF. The plugin's styles reset some of Obsidian's own styles. Now they apply only to the plugin itself.

## [2.2.0](https://github.com/dsebastien/obsidian-transcriber/compare/2.1.1...2.2.0) (2026-11-17)

You can now choose where the text of a transcription goes. The new settings are in Settings, Transcriber, under **Transcription settings**. They are all empty or off by default, so nothing changes until you set one. Thanks to bobhalford for the request.

### Put transcription files in one folder

With a large media folder, the `.md` files got lost among the images. Set **Output folder** and every transcription file goes to that folder, whatever folder the image is in. The folder is created if it does not exist. Leave it empty and each file stays next to its image, as before.

**File name prefix** adds text in front of the name of each transcription file: `OCR_` gives `OCR_photo.md`. It works with and without an output folder, and it cannot contain `\ / : * ? " < > |`.

One thing to know: with an output folder, two images that have the same name (in two different folders) share one transcription file. The second one is skipped, or replaces the first when **Overwrite existing files** is on.

### Insert the transcription into the current note

Turn on **Insert into the current note** and the text goes into your note. No separate file is created.

- **Transcribe all images in current note**: each transcription goes in a new paragraph right after its image, in the order of the note.
- **Transcribe this image** (right-click an image embed in the editor): the text goes after the image.
- **Transcribe image** (right-click an image in the file explorer): the text goes into the note you have open. It lands after the image if the note embeds it, at the cursor if it does not. Reading view has no cursor, so there the text goes at the end of the note.

If no note is open (for example, the image itself is the active tab), a file is created as usual. Folder transcriptions always create files. In this mode, the frontmatter tags are not added and an existing transcription file does not stop the transcription, so running the action twice inserts the text twice.

### The notice says where the text went

When a single image is done, the notice now shows the path of the transcription file, or the note the text was inserted into. It stays on screen for 10 seconds. It also tells you when an image was skipped because its transcription already exists (**Overwrite existing files** is off).

### Documentation

The documentation now recommends `glm-ocr:latest` as the default model.

## [2.1.1](https://github.com/dsebastien/obsidian-transcriber/compare/2.1.0...2.1.1) (2026-09-28)

### Bug Fixes

* **plugin:** keep the support block from stacking on every settings refresh ([8b29433](https://github.com/dsebastien/obsidian-transcriber/commit/8b294339372cd86a8b2c0ddb508b6556980b81d1))

## [2.1.0](https://github.com/dsebastien/obsidian-transcriber/compare/2.0.0...2.1.0) (2026-09-27)

### Features

* **build:** fail the build on a lockfile the catalog review cannot parse ([bf8c60a](https://github.com/dsebastien/obsidian-transcriber/commit/bf8c60a28e9989199a039475fdbe29572603005d))
* **build:** make the rule floor check that it is still wired in ([fc1b76d](https://github.com/dsebastien/obsidian-transcriber/commit/fc1b76d7cb9a8d9cca19a88903a5602e7311c597))
* **build:** refuse commits that loosen the rules instead of fixing the finding ([7f18776](https://github.com/dsebastien/obsidian-transcriber/commit/7f1877633c299617da8bcdcac807d10e5776d18c))

### Bug Fixes

* **build:** exclude bun-types alongside @types/bun from the release-age gate ([dbb609e](https://github.com/dsebastien/obsidian-transcriber/commit/dbb609ef748ba0fa8406bb80a2b52cd490123d3e))
* **build:** harden the release path from the template ([c3a7dc2](https://github.com/dsebastien/obsidian-transcriber/commit/c3a7dc29097d2defbd4f65a0bcae7a04f91c07a0))
* **build:** rebuild versions.json from the published releases ([781d704](https://github.com/dsebastien/obsidian-transcriber/commit/781d70432c1604af9e607d7aabc4a977bf7115de))
* **deps:** move the fast-uri override off the vulnerable line ([1714ad5](https://github.com/dsebastien/obsidian-transcriber/commit/1714ad54d1ca7903ea7e319ebd2a5c9dab2b2be6))
* **plugin:** lowercase the newsletter line ([8085a68](https://github.com/dsebastien/obsidian-transcriber/commit/8085a6863baec1c4ae721b4e810dd246df4a1fa0))

## [2.0.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.7.0...2.0.0) (2026-08-29)

### ⚠ BREAKING CHANGES

* **plugin:** minAppVersion moves from 1.8.7 to 1.13.0 — the
declarative settings API (getSettingDefinitions) only exists there.

getSettingDefinitions() replaces the 311-line display() tab. The
framework re-invokes it on every update(), which drives the dynamic
parts: the model dropdown's options and the recommended-model rows are
recomputed from the installed-model list each render, and the stored
model stays visible flagged '(not found)' when it is not installed. The
installed-model refresh is loop-safe — a completed refresh only
re-renders when the list actually changed, so the render/refresh cycle
terminates. Test-connection, model installs and the custom-model row
are render rows; the support block rides the unlayered settings-stack
class.

The write path is now a single serialized persist-then-commit
updateSettings(mutator) shared by the tab AND the two model commands
(both wrote optimistically before); the Ollama service re-reads its
config strictly after a successful commit, where the old saveSettings
broadcast state that might never have been persisted. setControlValue
rejects type mismatches and unknown keys.

Fixed along the way: frontmatterTags was missing from the settings-load
backfill, so the saved value silently reset to '' on every restart.

94 tests (7 new write-path tests, mutation-checked ordering and
serialization; 4 latestMinAppVersion tests), tsc, lint
--max-warnings 0 and build green — the prefer-setting-definitions
advisory from the previous commit is now satisfied.

### Features

* **plugin:** declare the settings tab (Obsidian 1.13 declarative settings) ([abb6ccf](https://github.com/dsebastien/obsidian-transcriber/commit/abb6ccff86d681be78c36a4ef78814a007a7d611))
* **plugin:** show what's new in a tab instead of a modal dialog ([c1f4bc6](https://github.com/dsebastien/obsidian-transcriber/commit/c1f4bc67c8dc27d504b325ff259da8db57f67fa1))
* **plugin:** surface support CTAs everywhere users can see them ([cd23cba](https://github.com/dsebastien/obsidian-transcriber/commit/cd23cba91b143e81c9478c22b74fbe649f9c4495))

### Bug Fixes

* **build:** align with the catalog reviewer's archive, ruleset and audit ([849459a](https://github.com/dsebastien/obsidian-transcriber/commit/849459a8f3d7495b74843d3125ec2834325e6b92))
* **plugin:** harden model discovery and the settings pane after review ([8da48fc](https://github.com/dsebastien/obsidian-transcriber/commit/8da48fcf13b90442df2a231b767544b6e1389a5a))

## [1.7.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.6.0...1.7.0) (2026-07-29)

### Features

* **plugin:** aggregate what's new dialogs across simultaneously updated plugins ([c757abd](https://github.com/dsebastien/obsidian-transcriber/commit/c757abdb5aad49e816a340686c3f66af85e457a2))

## [1.6.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.5.0...1.6.0) (2026-07-29)

### Features

* **plugin:** add Knowii community to the what's new dialog and harden it ([a0c9411](https://github.com/dsebastien/obsidian-transcriber/commit/a0c941142d6f7c0368db1a5d57b709f79663754a))

## [1.5.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.4.1...1.5.0) (2026-07-27)

### Features

* **plugin:** show a what's new dialog once after plugin updates ([f6527f2](https://github.com/dsebastien/obsidian-transcriber/commit/f6527f25b68f046cdce2f6ac23e016690ab2ed3c))

## [1.4.1](https://github.com/dsebastien/obsidian-transcriber/compare/1.4.0...1.4.1) (2026-07-17)

## [1.4.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.3.2...1.4.0) (2026-05-15)

### Features

* **plugin:** add frontmatter tags settings ([#1](https://github.com/dsebastien/obsidian-transcriber/issues/1)) ([fbc4ecc](https://github.com/dsebastien/obsidian-transcriber/commit/fbc4ecc55bfa0daac717950121f7c4acb0bc10f6))

## [1.3.2](https://github.com/dsebastien/obsidian-transcriber/compare/1.3.1...1.3.2) (2026-05-14)

## [1.3.1](https://github.com/dsebastien/obsidian-transcriber/compare/1.3.0...1.3.1) (2026-05-13)

## [1.3.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.2.0...1.3.0) (2026-04-06)

### Features

* **all:** added more support for transcribing in different contexts ([806cf68](https://github.com/dsebastien/obsidian-transcriber/commit/806cf680727fc0ab85a13b3c7c07b3254c9506f0))
* **all:** updated docs ([a8a8144](https://github.com/dsebastien/obsidian-transcriber/commit/a8a8144dac957e58382fdc9f5ecb577ab81d443f))

## [1.2.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.1.0...1.2.0) (2026-03-26)

### Features

* **all:** updated default recommended model ([5d9efa3](https://github.com/dsebastien/obsidian-transcriber/commit/5d9efa312298c8c244b1804f57e1e8a5d3bb3a31))

## [1.1.0](https://github.com/dsebastien/obsidian-transcriber/compare/1.0.0...1.1.0) (2026-03-08)

### Features

* **all:** updated ([277c72d](https://github.com/dsebastien/obsidian-transcriber/commit/277c72d68280482b799cf8187f66b7a28efbc094))

## 1.0.0 (2026-03-08)

### Features

* **all:** added commands and improved docs ([f4e3da1](https://github.com/dsebastien/obsidian-transcriber/commit/f4e3da15ab0bece6462cf3f07c6111b066ea5848))
* **all:** improved default prompt ([ddead74](https://github.com/dsebastien/obsidian-transcriber/commit/ddead74fbe0e4abeb31ebfa81f13622a98b1a8ad))
* **all:** improved logging and notifications ([f93230c](https://github.com/dsebastien/obsidian-transcriber/commit/f93230cd26cf9d7ee217509f474bc0a7d999daf5))
* **all:** improved settings and model download ([7cc2b4a](https://github.com/dsebastien/obsidian-transcriber/commit/7cc2b4af7644bfcf3ec4b583e45ade779707f466))
* **all:** init ([1843038](https://github.com/dsebastien/obsidian-transcriber/commit/18430387b41b2ef1ce02636527f1878531f26372))













