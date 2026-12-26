# Relational String Theory (RST) 2.2

Relational String Theory (RST) is a table, field, and relationship naming convention for Claris FileMaker. Developer names stay short, numbered, and permanent. Human meaning lives beside the name—in FileMaker 26 DDL annotations, display-name JSON, relationship graph notes, and the Persistent Data Store.

The point is simple: a client rename, a typo fix, or a translation into another language never has to touch the thing relationships, scripts, calculations, and AI agents already depend on.

Brian Ginn has used and revised RST since 2007. The 2018 v1.22 write-up and introduction video are at https://vimeo.com/271791959. This repository is the source (`https://codeberg.org/usermac/Relational_String_Theory`, local NAS mirror `ssh://git@ugreen-nas.tail824f98.ts.net:2222/usermac/Relational_String_Theory.git`).

**RST 2.0** adapted the convention for FileMaker Pro 26 and Claris's Agentic Development Kit (ADK). **RST 2.1** (December 2026) tightened the linking invariants, relationship graph hygiene, and add-as-needed agentic workflow. **RST 2.2** (December 2026) restores **`t0` as Table #0** (`position: 0`, created first in every greenfield RST file) as the dedicated `0`-record, global-only **Session Globals** table ahead of on-demand entity tables `t1`, `t2`, `t3`, … while keeping `t0 = 1` as Field #1 on every table.

---

## The Linking Rhythm (Three Rules)

You should be able to read a relationship predicate at a glance without decoding prefixes like `id_`, `pk_`, or `fk_`. Three rules give RST its rhythm.

### 1. Table `t0` First, Then On-Demand Entity Tables (`tN` = Primary Key)

Every greenfield RST file starts with **Table `t0`** at **`position: 0`** (first in Manage Database > Tables; when creating a new `.fmp12` file in FileMaker Pro, rename FileMaker's auto-created starter table to `t0`). Table `t0` is the dedicated `0`-record, global-only **Session Globals** table—giving globals a fixed, universal home in every RST solution instead of stranding them in a mid-schema `tN` slot as later tables are added.

Entity and data base tables are created **on demand** as the solution grows—never pre-allocated as empty placeholder tables. Number them sequentially starting at **`t1`** (`t1`, `t2`, `t3`, …) using `max(existing t1..tN) + 1` with no gaps.

Every table owns the key field matching its own name:

- Table `t0` has global constant field `t0` (`Number`, `global: true`, initialized to `1` in the startup script).
- Table `t1` has primary key field `t1`.
- Table `t5` has primary key field `t5`.
- Table `t7` has primary key field `t7`.

On entity/data tables (`t1` and up), a primary key is typically a `Number` field with auto-enter calculation `Get ( UUIDNumber )`, indexed `All`, unique, not empty, and modification prohibited. Set `overwriteExisting: true` (uncheck *Do not replace existing value*) so duplicating a record always mints a fresh UUID. Any other unique key strategy works as long as it follows the same naming rule.

### 2. Primary Key to Foreign Key (`tN = tN`, Always PK ↔ FK)

When one table links back to another, it stores the parent table's key in a field named after that parent table.

For example, table `t5` owns primary key `t5`. When table `t7` links back to `t5`, `t7` has a foreign key field named `t5`. The relationship predicate reads cleanly across both sides:

```text
t5::t5  =  t7::t5
(PK)       (FK)
```

RST enforces two strict invariants on this rule:

1. **Foreign keys never hide in `dN` fields—even on Table `t0` (Session Globals).**  
   If `t0` holds an active record ID for `t6` or `t7` to link or filter against, that global field is named `t6` or `t7` (`t0::t7 = t7::t7`), never `d28` or `d35`. A `dN` field holds data or UI state, not a table key.
2. **One side is always the owning Primary Key (no FK-to-FK sibling shortcuts).**  
   On every `tN = tN` wire, one end must sit on a Table Occurrence (TO) of base table `tN` (its primary key) and the other end on the referencing table (its foreign key). Do not wire two child tables directly together FK-to-FK (for example, `t7::t1 = t4::t1` where neither table is `t1`). Chain through the owning parent occurrence (`t7 → t1 → t4`) so every key wire reflects true ownership.

### 3. The Universal Constant Field (`t0 = 1`) and Table `t0`

`t0` is both **Table #0** (Session Globals, always first at `position: 0`) and **Field #1** (`Number`, always holding the numeral `1`) on every table in the file.

- On **Table `t0`** (`0` records, all fields `global: true`), `t0::t0` is a global `Number` initialized to `1` in the startup script.
- On **data tables (`t1` and up)**, `tN::t0` auto-enters constant `1` with modification prohibited and indexing set to `All`.

Because every table carries `t0 = 1`, you get clean, symmetrical joins without unindexed `×` Cartesian joins:

- **Symmetrical link to Table `t0`:** `tN::t0 = t0::t0` (follows the exact `tN = tN` rhythm; global fields on `t0` can also be read directly from any context without a relationship wire).
- **Constant join between any two data tables:** `tA::t0 = tB::t0`.
- **Boolean-flag filter alongside a key predicate:** `t6::t6 = t7::t6  AND  t6::t0 = t7::d22` (`1 = flag`).

---

## Table `t0` (Session Globals), PDS, and Data Tables (`t1+`)

In FileMaker 26, non-entity state separates cleanly into three places so `Save a Copy as Clone` (`0` records) never wipes app configuration and multi-user sessions never contend for a shared 1-record lock (`Error 301`):

1. **Per-session and UI globals → Table `t0` (`position: 0`, `0` records, all fields `global: true`).**  
   Created upfront in every greenfield RST file, starting lean with `t0::t0` (`Number`, `global: true`, initialized to `1` in `Startup`). Add `t0::tM` global active-record foreign keys and `t0::d21`, `d22`, … global session/UI fields (active language, quick-search string, filter toggles, temporary staging buffers) on demand with no gaps. Because `t0` holds `0` stored records, it omits `d1`–`d10` per-record audit stamps.
2. **Static, clone-proof app configuration & assets → FileMaker 26 Persistent Data Store (`org.<app>…`).**  
   App version strings, `About` text, multi-language non-field UI label packs, code dictionaries, and deployed web-viewer bundles live in PDS under reverse-DNS keys so they survive `Save a Copy as Clone` automatically.
3. **Mutable organization & business records → Data tables (`t1`, `t2`, …).**  
   Any persistent record data—including a mutable organization/clinic profile if the solution needs one—lives in an audited data table starting at `t1`.

---

## From 200 Default Fields (1.22) to Add-As-Needed (2.2)

In the pre-ADK era, `FMDefaultFields.xml` (RST 1.22) stamped 200 pre-built fields (`t0`–`t21`, `d0`, `d1`–`d77`, and `*log` twins) onto every new table created in Manage Database. That was a practical starter kit for manual coding: a developer turned on whichever `tN` matched the table and left the rest waiting.

In the agentic age with ADK and the `filemaker` CLI, there is no reason to pre-populate unused `tN`, `dN`, or `*log` slots:

- **Table `t0` (Session Globals, `position: 0`)** starts with `t0::t0` (`global: true`), adding global `tM` foreign keys and global `d21+` session fields only as needed.
- **Each data table (`t1`, `t2`, … created on demand)** starts with only the **13 mandatory baseline fields**—jumping straight from `d10` to `d21`—plus any foreign keys (`tM`) known right now:
  1. `t0` — Constant `1` (required on every table).
  2. `tN` — The table's own primary key (on `t1` and up).
  3. `tM` — Only the foreign keys this table actually stores and links to (0 or more; add new `tM` fields later whenever a new relationship is added).
  4. `d1`–`d10` — Creation and modification audit fields (**mandatory on every data table `t1+`**, including join and child tables, so audit columns always sit at the exact same names everywhere; omitted on `0`-record global-only `t0`).
  5. `d21` — Focus field (**mandatory on every data table `t1+`**; on `t0`, `d21` is allocated when the first non-key session global is needed).

At data-table creation, **stop at `d21`**. If a table only needs one data field right now, `d21` is enough. As development continues and new business data fields are needed, start at **`d22`**, then **`d23`**, sequentially with no gaps.

No `*log` twins are added unless a change explicitly asks for them.

### Reserved Helper Band (`d11`–`d20`): Keep the Gap, Skip by Default

The 10-slot band between `d10` and `d21` is **`d11`–`d20`**. Keep the number gap so `d21` stays the universal Focus field across every data table, old and new—but **do not create `d11`–`d20` up front**. Because unused slots are skipped during table creation, keeping the gap costs zero bloat.

When a data table later needs internal or UI plumbing, create only the slot you need from `d11`–`d20` instead of mixing plumbing into business data at `d22+`:

- `d11` — Select / mark flag (`Number`, `1` when selected).
- `d12` — Stored Quick-Find search rollup calculation (or selected-items summary count).
- `d13` — Summary count of the table's primary key (`tN`).
- `d14` — Unstored UI / found-count helper calculation.
- `d15`–`d20` — Additional internal or UI helper calculations/summaries only (**never** business data, and **never** foreign keys).

---

## Tables & Field Bands

| Name | Role | Notes |
| --- | --- | --- |
| Table `t0` | Session Globals table (`position: 0`) | **Always first table in the file.** `0` stored records; every field `global: true` (`t0::t0 = 1`, on-demand `t0::tM` FKs, on-demand `t0::d21+` session globals; omits `d1`–`d10`). |
| Tables `t1`…`tN` | On-demand entity & data tables | Created on demand sequentially starting at `t1` with no gaps. |
| Field `t0` | Constant `1` | Field #1 on every table (`global: true` init `1` on `t0`; auto-enter `1` indexed `All` on `t1+`). Used for constant joins and boolean-flag filters. |
| Fields `t1`…`tN` | Primary & foreign keys | Primary key on its owning table (`t1`–`tN`); foreign key on any table (including `t0`) that references it. Add only the `tM` fields a table actually uses. |
| `d0` | Optional constant `"X"` | Off by default in 2.x. Historically used for constant joins or deletion marks. |
| `d1`–`d5` | Create audit | **Mandatory on all data tables (`t1+`).** `d1` Date, `d2` Time, `d3` Timestamp, `d4` Name, `d5` Account. Prohibit modification. Omitted on `t0`. |
| `d6`–`d10` | Modify audit | **Mandatory on all data tables (`t1+`).** `d6` Date, `d7` Time, `d8` Timestamp, `d9` Name, `d10` Account. Prohibit modification. Omitted on `t0`. |
| `d11`–`d20` | Internal & UI helpers | **Reserved, skipped at creation.** Add on demand only: `d11` mark `1`, `d12` search rollup / selected count, `d13` PK summary count, `d14` found-count/UI calc, `d15`–`d20` internal helpers only. Never business data and never foreign keys. |
| `d21` | Focus | **Mandatory on all data tables (`t1+`).** The single field that says what a row is; creation stops here until more data fields are needed. (On `t0`, first non-key global slot, added on demand.) |
| `d22`… | Supporting data / additional globals | Added on demand starting at `d22`, sequentially with no gaps. |
| `*log` | Change-log twin | Off by default in 2.x. Use `d1`–`d10` or a dedicated audit/history table instead of 100 twin columns. |

`d21` and up is how you tell what a table holds without hunting for a legend.

---

## Relationship Graph & Table Occurrence Group (TOG) Rules

A clean naming convention loses its value if the graph itself is hard to read. RST enforces five practical rules for Anchor-Buoy TOGs:

- **Consistent Anchor-Buoy naming at every hop.**  
  The anchor TO for base table `t0` is `t0`, and for `tN` is `tN`. Buoy TOs follow `<anchor>_…_<targetTable>_<role>` consistently—even on deeper multi-hop chains (e.g., `t0_t8_values`, `t1_t6_runs`, `t1_t6_t7_shortlist_t2_ante`). Do not use role suffixes at depth 1 and drop them for bare table codes at depth 3.
- **Never overlap TO boxes on the canvas.**  
  Every TO placed via CLI or Manage Database must have non-overlapping coordinates and Anchor-Buoy color tinting. Overlapping boxes hide intermediate TOs and make relationship wires look like they plug into the wrong table.
- **Graph notes tell the story.**  
  Because `tN` and `dN` are opaque by design, place Relationship Graph notes (`graphNote` in the `filemaker` CLI) on the canvas to explain what each table and TOG represents.
- **Prune unreferenced buoys (and label cascade-delete buoys).**  
  Remove leftover buoys that nothing references so every box on the graph earns its keep. If a buoy exists purely to enforce schema `cascadeDelete` (with zero layout or script references), keep it and label that role in a graph note.
- **Document non-key filter joins explicitly.**  
  When a UI helper relationship filters on data values rather than keys (for example, matching a global category string on `t0` to a value-list category column, `t0::d28 = t0_t8_values::d22`), label it as a filter join so it is never mistaken for a broken `tN = tN` key link.

---

## Where Human Meaning Lives (FileMaker 26 & ADK)

The developer name (`tN`, `dN`) never changes for copy edits. Meaning lives in the layers beside it:

| Layer | Where It Lives | Purpose |
| --- | --- | --- |
| Developer name | Schema (`t0`, `t1`…`tN`, `dN`) | Opaque, permanent identifier used by keys, relationships, scripts, calculations, and agents. |
| Table comment | `table.description` (Manage Database > Tables `Comment`) | Human entity name and RST 2.2 signpost visible immediately on the Tables tab. |
| DDL field annotation | `options.aiAnnotation` / SaXML `<Annotation>` | Describes what the field is. Mandatory on **every** field in a table (`t0` included) in FileMaker 26 so `GetTableDDL` never omits un-annotated fields. |
| Field display names | `options.displayNames` JSON | Labels read by `FieldDisplayNames`. Use Claris-reserved keys (`fm_common`, `fm_export`, `fm_sort`, `fm_table_view`) plus language keys (e.g., `en`, `es`, `de`, `fr`, `zh-CN`, `zh-TW`) with no `fm_` prefix. Format the calculation as readable multiline FileMaker (`Let` + aligned `JSONSetElement` rows), using `\r` line breaks when authoring via `filemaker` CLI or SaXML. |
| Field comment | `comment` | On Field `t0` (Row 1 of every table), carries the RST 2.2 + `See Advanced...` + repo URL banner. On all other fields, carries a short human summary mirroring `aiAnnotation` for quick browsing in Manage Database. |
| Relationship Graph notes | `graphNote` | Top-left file-wide RST 2.2 legend banner plus per-table/per-TOG notes explaining entities, cascade-delete buoys, and non-key filter joins. |
| Persistent Data Store | Reverse-DNS keys (`org.<app>…`) | Clone-proof shared UI labels, translations, app metadata, and configuration—never `dN` names. |

### Manage Database Signposts (All Three Tabs)

Because `t0`, `t1`…`tN`, and `dN` are intentionally opaque, every RST 2.2 file places built-in signposts across all three Manage Database tabs so any developer opening the schema immediately sees the convention and where human labels live—without adding fake sentinel fields (FileMaker's empty `Comment:` input box when no field is selected is the New Field creation form and cannot be pre-populated):

1. **`Tables` tab (`table.description` / Table `Comment` column — visible immediately):**
   - **Table `t0` (`position: 0`, Row 1):**
     ```text
     Session Globals | RST 2.2 — See Fields > Advanced... (click header to toggle) | https://codeberg.org/usermac/Relational_String_Theory
     ```
   - **Each data table (`t1`, `t2`, …):**
     ```text
     <Entity Name> — RST 2.2 (field labels & JSON in Fields > Advanced...)
     ```
2. **`Fields` tab (Field `t0` banner + short mirrored comments + column toggle):**
   - **Field `t0` (Row 1 of every table, including Table `t0`):**
     ```text
     Constant 1 | RST 2.2 — See Advanced... (or click Options/Comments/Advanced header) | https://codeberg.org/usermac/Relational_String_Theory
     ```
   - **All other fields (`tN`, `tM`, `d1`–`d10`, `d21+`):** Keep a short human-readable summary in `comment` mirroring `aiAnnotation` so clicking a field or toggling the `Options / Comments / Advanced` column header once to **Comments** gives instant readability, while toggling again to **Advanced** (or clicking **Advanced...**) exposes the authoritative DDL annotation and localized `displayNames` JSON.
   - **Pretty-formatted `displayNames` calculation (`Advanced... > Customized field names...`):** Format every `options.displayNames` formula as clean multiline FileMaker with 2-space indentation and aligned `JSONSetElement` rows (never an unreadable single-line wall of text). When authoring via the `filemaker` CLI or SaXML, use carriage returns (`\r`, not Unix `\n`) for line breaks:
     ```filemaker
     Let (
       [
         _es  = Lower ( Trim ( t0::d21 ) ) = "es" ;
         _lbl = If ( _es ; "Modificado por" ; "Modified By" )
       ] ;
       JSONSetElement (
         "{}" ;
         [ "en"            ; "Modified By"    ; JSONString ] ;
         [ "es"            ; "Modificado por" ; JSONString ] ;
         [ "fm_common"     ; _lbl             ; JSONString ] ;
         [ "fm_table_view" ; _lbl             ; JSONString ] ;
         [ "fm_sort"       ; _lbl             ; JSONString ] ;
         [ "fm_export"     ; _lbl             ; JSONString ]
       )
     )
     ```
3. **`Relationships` tab (Top-left `graphNote` file legend — visible immediately):**
   - Place a compact banner note in the top-left corner of the Relationship Graph above your table/TOG notes:
     ```text
     RST 2.2 (Relational String Theory)
     Table/field names (t0, t1..tN, dN) are permanent developer IDs.
     Human labels & i18n JSON: Manage Database > Fields > Advanced...
     (Click "Options / Comments / Advanced" column header to toggle)
     Spec: https://codeberg.org/usermac/Relational_String_Theory
     ```

### ADK Standards (`rst` Pack & `.adk/standards/`)

The `filemaker` CLI does not read `/Users/Shared/FileMaker/Shared/FMDefaultFields.xml`; `create:table` always creates an empty table and one table occurrence.

This repository ships an installable ADK standards pack (**pack name: `rst`**, plugin `rst-filemaker-standards@relational-string-theory`) containing both files:

- **`naming.md`** — States Table `t0` first (`position: 0`, Session Globals), `t1`…`tN` data tables, primary/foreign key rules, field `t0 = 1`, `dN` bands, Anchor-Buoy TOs, Manage Database signposts, and FileMaker 26 metadata (`aiAnnotation` + pretty-printed `displayNames` JSON).
- **`patterns.md`** — Replaces ADK's baseline `## Blank layout` and `## Creating a table` sections in full so agents create `t0` first and build `t1+` data tables with the RST 2.2 13-field baseline instead of ADK's default `ID` / `recCreateTimestamp` baseline.

Install once on a machine with Claude Code (`claude plugin marketplace add https://codeberg.org/usermac/Relational_String_Theory.git` then `claude plugin install rst-filemaker-standards@relational-string-theory`), and enable in any ADK project with `adk standards use rst`. On machines without Claude Code's plugin cache, copy `rst-filemaker-standards/standards/naming.md` and `patterns.md` into the project's `.adk/standards/` directory.

`FMDefaultFields.xml` remains in this repository as the legacy RST 1.22 starter file for manual Manage Database work. See [README.md](README.md) for the short overview and [FMDefaultFields-and-ADK.md](FMDefaultFields-and-ADK.md) for `FMDefaultFields.xml`, `#_FMI_1` tags, and `duplicate:table`.

---

## Version History (`1.22` → `2.0` → `2.1` → `2.2`)

| Version | Era / Context | What Changed |
| --- | --- | --- |
| **1.22** | 2018 (Manual Manage Database) | `FMDefaultFields.xml` pre-stamped 200 fields (`t0`–`t21`, `d0`, `d1`–`d77`, and `*log` twins) on every new table. Meaning lived in field `comment` via `FieldComment ( Get ( FileName ) ; GetFieldName ( Self ) )` (credit to the HomeBase blog for the pattern). |
| **2.0** | 2026 (FileMaker 26 + ADK) | Dropped pre-stamped `*log` twins by default. Replaced comment-only labels with mandatory FileMaker 26 `aiAnnotation` and `displayNames` JSON. Moved convention rules to ADK `.adk/standards/`. |
| **2.1** | December 2026 (Graph & Agentic Refinements) | Reaffirmed the add-as-needed agentic workflow: tables created on demand, mandatory 13-field baseline on every data table (`t0`, `tN`, `d1`–`d10`, `d21`) plus needed `tM` FKs, stopping at `d21` until `d22+` is needed. Kept `d11`–`d20` as a reserved, skipped-by-default internal/UI helper band. Tightened linking rules (`PK ↔ FK`, never hide FKs in `dN`) and Anchor-Buoy TOG hygiene. |
| **2.2** | December 2026 (Table `t0` First — Session Globals) | Restored **`t0` as Table #0** (`position: 0`, created upfront first in every greenfield RST file) as the dedicated `0`-record, global-only **Session Globals** table (`t0::t0 = 1` global, plus on-demand global `tM` FKs and `d21+` session globals; omits `d1`–`d10`), while keeping `t0 = 1` as Field #1 on every table. Static, clone-proof app config and label packs stay in FileMaker 26 PDS (`org.<app>…`), and mutable entity/data records start cleanly at `t1` on demand. |

---

Brian Ginn
