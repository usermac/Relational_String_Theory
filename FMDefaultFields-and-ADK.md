# FMDefaultFields.xml and the Agentic Development Kit

Checked against the `filemaker` CLI help shipped with ADK 0.18.0 on this Mac, and against the live `FMDefaultFields.xml` in this repository.

`FMDefaultFields.xml` is the file FileMaker Pro's Manage Database dialog reads when a person creates a table. The FileMaker CLI does not read it. `create:table` creates an empty table even when the file option that turns default fields on is set.

## What FileMaker Pro uses

FileMaker Pro, for a person creating a table in Manage Database, needs the copy at:

`/Users/Shared/FileMaker/Shared/FMDefaultFields.xml`

On Windows the same file is `C:\ProgramData\FileMaker\Shared\FMDefaultFields.xml`.

FileMaker 19 and later ignore the older name `DefaultFields.xml`. With **Add default fields to newly defined tables** on, a new table in that dialog receives the fields in the shared file. Creating a table picks the file up without quitting FileMaker. The checkout in this repository is the source. The shared-folder file is an untracked copy, and it is the file Pro loads.

The CLI can turn that switch on. `update:fileOptions` takes `useDefaultFields`. The help text for that key says it gives every table created afterwards FileMaker's default fields, and that `create:table` adds none.

## What the filemaker CLI does

ADK schema work goes through the `filemaker` CLI (`fm-cli`). It reaches the file recorded in an ADK project's `adk.json`, hosted or local, whether or not FileMaker Pro has the file open.

`create:table` takes:

- `name`
- `ownerId`
- `description`
- `position`
- `tags`
- `occurrence` (name, graph placement, and tags for the table occurrence FileMaker makes with the table)

It has no key for a defaults file and no key that means "add the default fields." The table it creates has no fields of its own until later operations add them.

Each field is a separate `create:field`. That operation can set the attributes an RST field needs:

- `type` and `fieldType`
- `comment`
- `tags`
- `id`, when a copy between files must keep the same field id
- `options.primaryKey`
- `options.autoEnter` (calculation, creation and modification stamps, constant, serial)
- `options.aiAnnotation` (the comment FileMaker prefers when describing the field)
- `options.displayNames` (a calculated label shown in place of the field name)

There is no operation that accepts `FMDefaultFields.xml` and stamps it onto a table. ADK does not need a copy of that XML, and it does not look in the shared folder.

## What ADK needs

ADK needs the naming convention written as rules the agent resolves before it names anything, then a batch of `create:field` operations that build the fields for that table.

Before creating a table, field, table occurrence, layout, script, custom function, or value list, the agent runs `adk standards` and follows three layers:

1. **Baseline.** ADK's built-in `naming.md` and `patterns.md`. A primary key is `ID`. A foreign key is `ID_` plus the table it points at, such as `ID_Contact`. Every table gets four housekeeping fields: `recCreateAccountName`, `recCreateTimestamp`, `recModifyAccountName`, `recModifyTimestamp`.
2. **Pack.** One optional standards pack the project declares.
3. **Project.** `.adk/standards/` in that ADK project. These files win where they state a rule for the same kind of element.

A later layer replaces a rule only where it says something about the same thing. Silence leaves the earlier rule in force. For `patterns.md`, a later `##` section replaces the earlier section with the same heading in full.

An RST pack, or a project's `.adk/standards/naming.md` and `patterns.md`, is the solid place for this convention.

- `naming.md` states `tN` tables, the primary key named after the table, a foreign key named after the parent table, and the `dN` bands.
- `patterns.md` replaces the **Creating a table** section with the fields every new table gets, in order.

After that, `adk standards` is the check that the agent is on RST. The shared XML stays the injector for the Manage Database dialog. The standards files are what the agent follows.

This repository is the RST source. It is not an ADK project: there is no `adk.json` here. The standards files live in each ADK project, or in one pack installed once and declared with `adk standards use`.

`naming.md` is applied rule by rule. A short file that only restates table names leaves field names on the baseline, so the RST file has to state the field rules themselves. `patterns.md` is applied section by section, so the RST **Creating a table** section has to be the whole section, not a note added under the baseline list.

## How a new table gets the fields

Two CLI paths, both explicit.

**Create the fields.** `create:table`, then one `create:field` per field the rules require. The agent allocates the next `tN` from the file and adds only the foreign keys that table stores.

**Duplicate a template.** `duplicate:table` copies a table that already holds the field set. The copy keeps every field, with the original field ids and every attribute, including attributes the CLI has no key for. Calculations, auto-enter, validation, and display names are rebased onto the copy's occurrence. The copy has no records, no relationships, and no extra table occurrences. That is the closest thing to dropping a prepared set onto a new table. The template has to already exist inside a FileMaker file. The CLI still does not open the XML.

`TagList` in the XML (`#_FMI_0`, and `#_FMI_1` on `d21`) maps to the CLI's `tags` array, without the leading `#`. The primary-key mark is `options.primaryKey`, not a tag.

## The 200-field file and RST 2.2

The live `FMDefaultFields.xml` is the 1.22 set.

- Root `FMDefaultFields` version `2.1.0.0`, source `19.0.1`, locale English.
- `ObjectList` membercount 200, ids 1 through 200, `t0` through `d77log`.
- `t0` is a constant `1`.
- `t1` through `t21` are number fields whose auto-enter calculation is the commented `Get(UUIDNumber)`, each with a `*log` text field.
- `d0` auto-enters `"X"`.
- `d1` through `d5` are creation metadata. `d6` through `d10` are modification metadata.
- `d11` through `d20` are internal and UI helpers. `d21` is the focus field, tagged `#_FMI_1`.
- `d22` through `d77` are further data fields, each with a log twin.
- The file does not set field display names or DDL annotations. Comments carry the meaning.

The RST 2.2 rules used with the agent are narrower (see [RST 2.2](RST-2.2.md)).

- Table `t0` (`position: 0`, `0` records, all fields `global: true`) is created first in every greenfield file for Session Globals (starting with `t0::t0 = 1`, adding global `tM` foreign keys and `d21+` session globals on demand).
- Data tables are created on demand (`t1`, `t2`, … sequentially with no gaps).
- Field `t0` (`1`) on every table (`global: true` initialized to `1` on `t0`; auto-enter `1` indexed on `t1+`).
- Primary key named after the table (`Get(UUIDNumber)` with `overwriteExisting: true`) on every data table (`t1+`), omitted on `0`-record global-only `t0`.
- Foreign keys added only for parents the table actually links to, always named `tM` (never hidden in `dN`, even on `t0`), and always linked `PK ↔ FK` (no FK-to-FK sibling shortcuts).
- `d1` through `d10` mandatory on every data table (`t1+`; omitted on `0`-record global-only `t0`).
- `d11` through `d20` reserved for internal and UI helpers and skipped at table creation.
- `d21` Focus mandatory on every data table (`t1+`); creation stops at `d21` until `d22`, `d23`, … are needed.
- No `*log` field unless the change asks for one.
- Human meaning goes in non-empty `aiAnnotation` and `displayNames` JSON on every field, graph notes on the relationship graph, or the persistent data store (which also holds static, clone-proof app config and UI label packs). The developer name stays `tN` or `dN`.

Putting all 200 fields on every ADK-created table follows the XML and misses 2.2. `FMDefaultFields.xml` stays in this repository as the legacy 1.22 Manage Database file, while ADK projects enforce RST 2.2 through `.adk/standards/naming.md` and `patterns.md`. See [RST 2.2](RST-2.2.md) for the complete specification.

## Summary

| Consumer | What it reads | What a new table receives |
| --- | --- | --- |
| FileMaker Pro, Manage Database | `/Users/Shared/FileMaker/Shared/FMDefaultFields.xml`, when the file option is on | The fields in that file |
| `filemaker` / ADK `create:table` | The op's own keys. The defaults file is not an input | An empty table and one table occurrence |
| ADK agent | `adk standards`: baseline, then pack, then `.adk/standards/` | The fields those rules require, written with `create:field` or copied with `duplicate:table` |
