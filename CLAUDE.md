# esp-knowledge — notes for agents

Central knowledge hub for ESP development: boards, chips, ESP-IDF, components, and lessons learned.
It holds reusable facts. Project-specific knowledge (server contracts, test plans) stays in the
project repos, which link here.

**Read [INDEX.md](INDEX.md) first.**

## Rules

- **Say how you know.** Mark each fact as *verified on hardware (date)*, *from schematic/datasheet*, or
  *unverified*. When you find a fact wrong, fix it here and note the date.
- **One file per subject** (one board, one chip, one tool). Keep files short; split when one grows past
  ~300 lines.
- **Lessons** go in `lessons/YYYY-MM-DD-<topic>.md`: what happened, why, what to do next time.
  Fold a lesson into the board/chip file once it is a settled fact.
- **Vendor files** (schematics, datasheets, demos, flash tools) go in `vendor/<board-or-chip>/`,
  unchanged. `vendor/` is git-ignored; link to files there by relative path.
- **No secrets or identities:** no passwords, tokens, keys, IMEI/ICCID/IMSI, MAC addresses, or personal data.
- Add every new file to `INDEX.md`.
