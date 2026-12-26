# Relational String Theory (RST) 2.2 — Naming Standards

This pack layers over the universal FileMaker baseline (`filemaker-standards`) and replaces baseline naming for tables, table occurrences, fields, layouts, value lists, and FileMaker 26 metadata. Source specification: `https://codeberg.org/usermac/Relational_String_Theory`.

## Core Principle

Developer names (`t0`, `t1`…`tN`, `dN`) are short, numbered, and permanent. Human meaning never lives in the developer name — it lives beside the name in Table comments (`table.description`), FileMaker 26 DDL field annotations (`options.aiAnnotation`), pretty-printed localized field display names (`options.displayNames` JSON), Field comments (`comment`), Relationship Graph notes (`graphNote`), and the Persistent Data Store (`org.<app>…`).

## Tables

- **Table `t0` first (`position: 0`, Session Globals):** Every greenfield RST file starts with base table **`t0`** at `position: 0` (`0` stored records, every field `options.global: true`). It omits `d1`–`d10` per-record audit fields.
- **Data tables (`t1`…`tN`):** Create entity and data tables on demand starting at `t1` (`t1`, `t2`, `t3`, …) sequentially (`max(existing t1..tN) + 1`) with no gaps and no pre-allocated empty placeholder tables.
- Do not name tables after business entities (`Contact`, `Invoice`) or join pairs (`ContactEvent`); put the entity story and RST 2.2 signpost in `table.description` (Manage Database > Tables `Comment`) and Relationship Graph `graphNote`:
  - **Table `t0` `description`:** `Session Globals | RST 2.2 — See Fields > Advanced... (click header to toggle) | https://codeberg.org/usermac/Relational_String_Theory`
  - **Data tables (`t1`…`tN`) `description`:** `<Entity Name> — RST 2.2 (field labels & JSON in Fields > Advanced...)`
- Never leave FileMaker's default table names (`Table`, `Table 2`).

## Table occurrences

- **Anchor-Buoy TOGs:** The default anchor Table Occurrence (TO) for base table `t0` is `t0`, and for base table `tN` is `tN`.
- **Buoy TOs:** Every buoy TO follows `<anchor>_…_<targetTable>_<role>` in lowercase with an explicit `_<role>` suffix at every hop (for example, `t1_t1_all`, `t1_t2_contacts`, `t1_t3_deals`, `t1_t3_deals_t2_contact`, `t0_t1_active`). Never drop the role suffix on deeper hops, and never leave `t1 2`.
- **Strict `PK ↔ FK` linking:** Every key relationship predicate reads `parent::tN = child::tN`, where one side sits on a TO of base table `tN` (its owning primary key). Never wire sibling child tables FK-to-FK (`t3::t1 = t2::t1`); chain through the owning parent TO.
- **Constant & boolean-flag filter joins:** Use `tA::t0 = tB::t0` (`1 = 1`) instead of unindexed Cartesian `×` joins, and `tA::t0 = tB::dN` (`1 = flag`) for boolean filters. Document non-key filter joins and `cascadeDelete`-only buoys with a `graphNote`.
- **Canvas discipline:** Zero overlapping TO boxes on the Relationship Graph, with consistent Anchor-Buoy color tinting, a top-left file-wide RST 2.2 legend `graphNote` (pointing to `Manage Database > Fields > Advanced...`, the `Options / Comments / Advanced` column toggle, and `https://codeberg.org/usermac/Relational_String_Theory`), and per-table/per-TOG `graphNote` entries explaining every table and TOG.

## Fields

RST replaces baseline `ID`, `ID_<Table>`, `recCreate*`/`recModify*`, `_calc`/`_unstored`/`_summary`/`_global` suffixes, and descriptive grouping prefixes (`Address_City`) with numbered RST bands:

- **Field `t0` (Constant `1` on every table):**
  - On Table `t0`: `t0::t0` is `number`, `options.global: true`, initialized to `"1"` (and re-asserted in `Startup`).
  - On data tables (`t1` and up): `tN::t0` is `number`, auto-enter constant `"1"`, `prohibitModification: true`, `indexing: "all"`.
- **Primary key (`t1`…`tN`):** Every data table `tN` (`t1+`) owns primary key field `tN` (`number`, `options.primaryKey: true`, auto-enter calc `Get ( UUIDNumber )` with `alwaysEvaluate: true`, `overwriteExisting: true`, `prohibitModification: true`, `indexing: "all"`, validation `notEmpty: true`, `unique: true`, `strict: true`). Omitted on `0`-record global-only `t0`.
- **Foreign keys (`tM`):** A foreign key referencing table `tM` is named `tM` (`number`, `indexing: "all"`). Add only the `tM` fields a table actually links to. **Never store a foreign key in a `dN` field — even on Table `t0` (`t0::t1`, never `t0::d28`).**
- **Mandatory create & modify audit band (`d1`–`d10` on `t1+`, omitted on `t0`):** Every data table (`t1+`) carries all ten audit fields with `prohibitModification: true`:
  - `d1` (`date`, `creationDate`), `d2` (`time`, `creationTime`), `d3` (`timestamp`, `creationTimestamp`), `d4` (`text`, `creatorName`), `d5` (`text`, `creatorAccount`)
  - `d6` (`date`, `modificationDate`), `d7` (`time`, `modificationTime`), `d8` (`timestamp`, `modificationTimestamp`), `d9` (`text`, `modifierName`), `d10` (`text`, `modifierAccount`)
- **Reserved internal/UI helper band (`d11`–`d20`):** Keep the numbering gap and **skip `d11`–`d20` at table creation**. Allocate individual slots on demand only (`d11` mark `1`, `d12` search rollup / selected count, `d13` PK summary count, `d14` found-count/UI calc, `d15`–`d20` internal summaries/calcs). Never store business data or foreign keys in `d11`–`d20`.
- **Focus field (`d21`):** Mandatory on every data table (`t1+`) — the primary human identifier saying what a row is. Stop at `d21` on initial creation unless more fields are immediately needed. On `t0`, `d21` is the first non-key session global slot, allocated on demand.
- **Supporting data / additional session globals (`d22`, `d23`, …):** Added on demand sequentially with no gaps. Do not pre-populate 200 fields from legacy `FMDefaultFields.xml`, do not add `_calc`/`_unstored`/`_summary`/`_global` suffixes, and do not create `*log` twin fields unless explicitly requested.
- **Mandatory FileMaker 26 Meaning Metadata & Manage Database Signposts on every field (`t0` included):**
  - `options.aiAnnotation`: Non-empty semantic description on **every** field in the table (in FileMaker 26, once any field in a table has an annotation, `GetTableDDL` omits un-annotated fields).
  - `options.displayNames`: Enabled calculation returning a JSON object with Claris-reserved keys (`fm_common`, `fm_table_view`, `fm_sort`, `fm_export`) plus ISO language keys (`en`, `es`, … without `fm_` prefix). Always pretty-format the formula as multiline FileMaker (`Let` + 2-space-indented, aligned `JSONSetElement` rows), using `\r` (not `\n`) for line breaks when writing via the `filemaker` CLI.
  - `comment`:
    - On **Field `t0`** (Row 1 of every table): `Constant 1 | RST 2.2 — See Advanced... (or click Options/Comments/Advanced header) | https://codeberg.org/usermac/Relational_String_Theory`
    - On **all other fields** (`tN`, `tM`, `d1`–`d10`, `d21+`): short human summary mirroring `aiAnnotation` for quick Manage Database browsing. Never add dummy/sentinel fields to display help text.

## Layouts

- **Blank context layouts:** `_CTX_t0`, `_CTX_t1`, … `_CTX_tN` — one hidden, zero-object layout per base table on its anchor TO (`t0`, `t1`, … `tN`).
- **Interactive layouts:** Clear user-facing names (`CRM`, `Accounts Table`), or localized dynamically inside the layout chrome via `FieldDisplayNames` and `GetPersistentData`.
- **Print layouts:** `Print_<tN>`.

## Value lists

- Name value lists `vl_tN_dN` (when bound to a specific field's codes) or `vl_<Role>` (`vl_Language`). Never encode translated display labels into the value list name; store stable codes in records where values represent states or stages.

## Persistent Data Store

- Use reverse-DNS keys (`org.<app>.…`) for static, clone-proof app configuration, UI label packs, dictionaries, and web-viewer bundles. Never use RST `dN` names for PDS keys.
