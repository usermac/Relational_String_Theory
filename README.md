# Relational String Theory

Relational String Theory (RST) is an independent, open-source community field and table naming convention by Brian Ginn that works with Claris FileMaker (not affiliated with, sponsored by, or endorsed by Claris International Inc.). Developer names stay short and stable. Human meaning lives beside the name, in a comment, a field annotation, or a display name. The point is that a client rename, a typo, or a subjective label never has to touch the thing scripts, relationships, and agents already use.

Brian Ginn has used and revised it since 2007. The 2018 write-up, and the introduction video, are here: https://vimeo.com/271791959

This repository is the source: `https://github.com/usermac/Relational_String_Theory` (Codeberg mirror: `https://codeberg.org/usermac/Relational_String_Theory`, local NAS mirror `ssh://git@ugreen-nas.tail824f98.ts.net:2222/usermac/Relational_String_Theory.git`).

## Names

Every greenfield file starts with table `t0` first (`position: 0`) as the `0`-record, global-only **Session Globals** table, followed by entity and data tables created on demand in order (`t1`, `t2`, `t3`, …) with no gaps. A table is `tN`, and its primary key field has the same name. Table `t4` stores its own id in field `t4`. A child that points at `t4` stores that id in its own field `t4`. The relationship predicate is `tN.tN = tM.tN`. Foreign keys are always named after the parent table—never placed in a `dN` field, even on the `t0` globals table—and one side of every `tN = tN` link is always that table's own primary key (no FK-to-FK shortcuts between sibling child tables). The graph note is where the table's story goes. Key fields on `t1` and up are `Get(UUIDNumber)` when you want that; uncheck *Do not replace existing value* (`overwriteExisting: true`) so `Duplicate Record` mints a fresh UUID. Any other unique value works.

`t0` is both Table #0 (Session Globals, always first in the table list) and Field #1 on every table: a number holding `1` (`global: true` initialized to `1` at startup on table `t0`; auto-entering `1` on `t1` and up) for constant joins and boolean-flag filters. Static, clone-proof app config and UI label packs live in FileMaker 26's Persistent Data Store (`org.<app>…`).

Data fields are `dN`.

| Names | Role |
| --- | --- |
| Table `t0` | Session Globals table (`position: 0`, `0` records, all fields `global: true`). Always first. |
| Field `t0` | Constant `1`. Field #1 on every table (`global: true` on `t0`; auto-enter `1` on `t1+`). |
| `t1`…`tN` | On-demand data tables, and each table's primary key. The same name on another table (including `t0`) is the foreign key. |
| `d1`–`d5` | Creation date, time, timestamp, name, account. Mandatory on every data table (`t1+`); omitted on `t0`. |
| `d6`–`d10` | Modification date, time, timestamp, name, account. Mandatory on every data table (`t1+`); omitted on `t0`. |
| `d11`–`d20` | Internal and layout helpers. Reserved and skipped at creation; never business data and never foreign keys. |
| `d21` | Focus. The field that says what a row is. Mandatory on every data table (`t1+`); creation stops here until more fields are needed. |
| `d22`… | Supporting data (or additional session globals on `t0`), added on demand in order. |

`d21` and up is how you see what a table is about without reading a legend. Anchor-Buoy table occurrence groups keep consistent `<anchor>_…_<target>_<role>` names at every hop, never overlap boxes on the relationship graph canvas, and use graph notes to tell each table and group's story.

## Two field sets

**The file in this repository** is the 1.22 set, wrapped so FileMaker 19 and later will load it. `FMDefaultFields.xml` holds 200 fields, `t0` through `d77log`. Each column has a `*log` twin. `t1` through `t21` are present on every new table, and you enable the one whose name matches the table. Comments carry the meaning. The root is `<FMDefaultFields version="2.1.0.0" Source="19.0.1" locale="English">`, with the fields in `<ObjectList membercount="200">`. Each field has an `id`.

**New work with an agent** uses the narrower 2.2 set (see [RST 2.2](RST-2.2.md)). Every greenfield file starts with table `t0` (`position: 0`, global-only Session Globals, starting with `t0::t0 = 1`), and each on-demand data table (`t1`, `t2`, …) starts with the 13 baseline fields—`t0`, its own `tN` primary key, `d1`–`d10`, and `d21`—plus only the `tM` foreign keys that table actually stores, skipping `d11`–`d20` until needed and adding `d22` and up only as needed. A log twin is added only when the change asks for one. `d0` (a constant `"X"`) is optional. Putting all 200 fields on every new table follows the XML file. It does not follow 2.2. `FMDefaultFields.xml` remains in this repository as the legacy 1.22 starter for manual work in Manage Database; agentic work with ADK builds tables and fields on demand from `.adk/standards/` instead of pre-populating 200 fields.

## Where the meaning goes

The developer name stays `tN` or `dN`. It is not renamed to suit a screen.

For years the visible label was the field comment, shown with `FieldComment(Get(FileName); GetFieldName(Self))`. That still works. Credit to the HomeBase blog for the pattern.

FileMaker Pro 26.0.1 adds two better places, and neither one is the field name:

- A DDL field annotation describes what the field is. `GetTableDDL` and natural-language finds use it. In FileMaker 26, once any field in a table has an annotation, `GetTableDDL` omits fields in that table that lack one, so every field on the table gets an annotation.
- Field display names are a JSON object on the field. `FieldDisplayNames` reads it. Reserved keys are `fm_export`, `fm_sort`, `fm_table_view`, and `fm_common`. A key of your own must not start with `fm_`. Layout labels do not pick these up unless a layout calculation calls `FieldDisplayNames`. Table View headers use `fm_table_view`.

To make RST 2.2 immediately discoverable inside Manage Database across all three tabs (without adding fake sentinel fields), put the RST 2.2 + `See Advanced...` + Codeberg URL banner in **Table `t0`'s table comment** (and entity summaries on `t1+` table comments), in **Field `t0`'s field comment** at Row 1 of every table (with short human labels mirrored in `comment` on `d21+` and other fields), and in a **top-left `graphNote` legend** on the Relationship Graph. See [RST 2.2](RST-2.2.md) for the exact templates.

The XML in this repository does not set annotations or display names. Comments still carry the meaning there. The FileMaker CLI can set both when it creates a field. See [FMDefaultFields and ADK](FMDefaultFields-and-ADK.md).

## FileMaker Pro

FileMaker 19 and later, including FileMaker Pro 26, load default fields only from a file named exactly `FMDefaultFields.xml`. The FileMaker 17 name `DefaultFields.xml` is ignored. The older `FMDefaultItems` wrapper is ignored.

| Platform | File Pro reads |
| --- | --- |
| Mac | `/Users/Shared/FileMaker/Shared/FMDefaultFields.xml` |
| Windows | `C:\ProgramData\FileMaker\Shared\FMDefaultFields.xml` |

Copy `FMDefaultFields.xml` from this repository to that path. In the file, turn on **Add default fields to newly defined tables** (File > File Options, Schema). For new files, the matching preference is **Add default fields to newly defined tables in new files**. Creating a table in Manage Database picks the shared file up without quitting FileMaker. Import, convert, and dragging a spreadsheet onto FileMaker do not use it.

An invalid shared file falls back to the copy inside the app, `FileMaker Pro.app/Contents/Resources/en.lproj/FMDefaultFields.xml`. That stock file has five fields: `PrimaryKey`, `CreationTimestamp`, `CreatedBy`, `ModificationTimestamp`, and `ModifiedBy`.

A few grammar notes from building the file:

- HTML comments are allowed. Spaces do not matter.
- A missing section such as `Validation` takes FileMaker's own default.
- `TagList` of `1` places that field on the layout FileMaker builds with the table. In this file `d21` is the one marked that way.
- `indexLanguage` can be `English`, `Default`, or `Unicode`.

Claris documents the mechanism here: https://support.claris.com/s/article/Default-Fields?language=en_US

## ADK and the FileMaker CLI

The Agentic Development Kit does not read `FMDefaultFields.xml`. The `filemaker` CLI creates schema with explicit operations. `create:table` makes an empty table and one table occurrence. The file option `useDefaultFields` still tells Manage Database to stamp the shared XML, and the CLI's own help says `create:table` adds none of those fields.

What an agent needs is the convention written as standards, then one `create:field` per field. Before it names a table or a field it runs `adk standards` and follows three layers: ADK's baseline, one optional pack, then `.adk/standards/` in that project. The baseline names a primary key `ID` and four housekeeping fields such as `recCreateTimestamp`. An RST `naming.md` has to state the `tN` and `dN` rules itself, because a file that only renames tables leaves fields on the baseline. An RST `patterns.md` replaces the whole **Creating a table** section with the fields every new table gets.

This repository is not an ADK project (there is no `adk.json` here), **and it ships an installable plugin & ADK standards pack (`rst`)** in `rst-filemaker-standards/` (bundling both `standards/` for Claris ADK and `skills/rst/SKILL.md` for Claude Code, Google Antigravity, and OpenAI Codex).

### Install from the Official Claude Plugin Directory

**Relational String Theory (RST)** is listed in Anthropic's official Claude Plugin Directory (`/rst` skill):

- https://claude.ai/customize/plugins/id/7646aacd-6a18-4e43-904d-4dca73582be5%40anthropic-plugin-directory?via=directory

### Install the Full Claris ADK Standards Pack (`adk standards use rst`)

For Claris ADK projects (which also require `.claude-plugin/META.json` + `standards/`), install `rst-filemaker-standards` once via Claude Code (using GitHub or the Codeberg mirror):

```bash
claude plugin marketplace add https://github.com/usermac/Relational_String_Theory.git
claude plugin install rst-filemaker-standards@relational-string-theory
```

(Or in one step inside Claude Code 2.1.275+:)

```text
/plugin install rst-filemaker-standards --marketplace https://github.com/usermac/Relational_String_Theory.git
```

Then enable the pack inside any Claris ADK project:

```bash
adk standards use rst
adk standards
```

To pull future updates (after bumping `version` in `plugin.json`):

```bash
claude plugin marketplace update relational-string-theory
claude plugin update rst-filemaker-standards@relational-string-theory
```

### Install in Google Antigravity (`agy`)

```bash
agy plugin install https://github.com/usermac/Relational_String_Theory/tree/master/rst-filemaker-standards
```

### Use in OpenAI Codex or other `SKILL.md` agents

Point your agent at `rst-filemaker-standards/skills/rst/SKILL.md` (or install via `npx codex-marketplace add usermac/Relational_String_Theory/rst-filemaker-standards --plugin`), and on machines without Claude Code's plugin cache copy `rst-filemaker-standards/standards/naming.md` and `patterns.md` into the project's `.adk/standards/` directory.

The full check against ADK 0.18.0, including `duplicate:table` as the way to copy a prepared field set, is in [FMDefaultFields and ADK](FMDefaultFields-and-ADK.md).

## In this repository

- `RST-2.2.md` is the full RST 2.2 specification: Table `t0` first for Session Globals, on-demand `t1`…`tN` table and field allocation, the `PK ↔ FK` linking rules, Manage Database signposts, pretty-printed `displayNames`, and relationship graph discipline.
- `rst-filemaker-standards/` + `.claude-plugin/marketplace.json` ship the full Claris ADK standards pack (`pack: "rst"`, `standards/`) plus the `/rst` skill for self-hosted GitHub/Codeberg marketplaces, Google Antigravity, and OpenAI Codex.
- `rst/` ships the standalone `/rst` Claude Code plugin (`relational-string-theory`, display name **Relational String Theory (RST)**) packaged specifically for Anthropic's public Claude Plugin Directory (no ADK-specific `META.json`).
- `FMDefaultFields.xml` is the source you copy into the shared folder.
- `FMDefaultFields-and-ADK.md` is how that file relates to the FileMaker CLI and to ADK standards.
- A local shortcut named `FileMaker Shared` may point at `/Users/Shared/FileMaker/Shared`. It is listed in `.gitignore` and stays off the remote.

Use the system at your own risk. It is built for a solution you design on purpose, and it is a poor fit for dropping a spreadsheet on FileMaker and keeping those column names.

Brian Ginn
