# esp-knowledge — notes for agents

Hardware facts that are true in any project: boards, chips, modules, quirks and vendor files. Procedures and
tool tips belong to espstack (`jRmx0/plugins`, folder `plugins/espstack/`), ESP-IDF APIs come from the Espressif docs, and project
decisions stay in the project repos, which link here.

**Read [INDEX.md](INDEX.md) first.**

## Rules

- **Say how you know.** Mark each fact as *verified on hardware (date)*, *from schematic/datasheet*, or
  *unverified*. When you find a fact wrong, fix it here and note the date.
- **One home per fact.** A fact lives in one file here. Projects link to it and never copy it. The only link form
  is `https://github.com/jRmx0/esp-knowledge/blob/main/<file>.md#<section-anchor>`.
- **Do not rename a file or heading without checking its links.** The CI lists the project links to sections that
  a PR changes or removes. The PR body's `## References` names each one with an issue URL or `no change: <reason>`,
  or says `none`.
- **One file per subject** (one board, one chip, one module). Keep files short; split when one grows past
  ~300 lines.
- **No lessons folder.** A lesson becomes a hub fact, an espstack skill fix, or a project decision.
- **Vendor files** (schematics, datasheets, demos, flash tools) go in `vendor/<board-or-chip>/`,
  unchanged. `vendor/` is git-ignored; link to files there by relative path.
- **No secrets or identities:** no passwords, tokens, keys, IMEI/ICCID/IMSI, MAC addresses, or personal data.
- Add every new file to `INDEX.md`.
