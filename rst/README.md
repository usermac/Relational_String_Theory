# Relational String Theory (RST) 2.2

An independent, open-source community plugin by Brian Ginn providing the **`/rst`** skill for designing, building, and auditing database schemas with **Relational String Theory (RST) 2.2**. Works with Claris FileMaker (not affiliated with, sponsored by, or endorsed by Claris International Inc.).

## What It Does

Relational String Theory keeps developer-facing table and field names short, numbered, and permanent (`t0`, `t1`…`tN`, `dN`), while storing human-readable meaning alongside them in FileMaker 26 metadata layers:

- **Table `t0` first (`position: 0`):** Dedicated `0`-record, global-only Session Globals table (`t0::t0 = 1`), followed by on-demand entity tables (`t1`, `t2`, …).
- **13-field data-table baseline (`t1+`):** `t0` constant `1`, primary key `tN` (`Get ( UUIDNumber )`), creation/modification audit band `d1`–`d10`, reserved helper band `d11`–`d20` (skipped at creation), and mandatory Focus field `d21` (with supporting fields `d22+` added on demand).
- **Strict `PK ↔ FK` linking:** Every key join reads `parent::tN = child::tN` with one side on the owning primary key; no foreign keys hidden in `dN` fields and no FK-to-FK sibling shortcuts.
- **FileMaker 26 meaning & Manage Database signposts:** Mandatory `aiAnnotation` on every field, pretty-formatted multiline `displayNames` JSON (`\r` line breaks), Table and Field `t0` comment banners, Relationship Graph legend notes, and reverse-DNS Persistent Data Store keys (`org.<app>…`).
- **PR lint checklist:** Included in `skills/rst/references/lint.md` for reviewing schema changes and brownfield files.

## Usage

Invoke `/rst` in Claude Code whenever designing, creating, or auditing FileMaker tables, fields, relationships, or schema XML.

## Data & Privacy

This plugin consists strictly of local Markdown documentation files (`SKILL.md` and `references/lint.md`). It executes no code, makes no network requests, and collects no user data.

## Specification, Affiliation & License

- Full specification: https://github.com/usermac/Relational_String_Theory
- Author: Brian Ginn (independent community project; not affiliated with or endorsed by Claris International Inc. FileMaker and Claris are trademarks of Claris International Inc.)
- License: MIT
