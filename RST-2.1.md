# Relational String Theory (RST) 2.1

Relational String Theory (RST) is a table, field, and relationship naming convention for Claris FileMaker. Developer names stay short, numbered, and permanent. Human meaning lives beside the name—in FileMaker 26 DDL annotations, display-name JSON, relationship graph notes, and the Persistent Data Store.

The point is simple: a client rename, a typo fix, or a translation into another language never has to touch the thing relationships, scripts, calculations, and AI agents already depend on.

Brian Ginn has used and revised RST since 2007. The 2018 v1.22 write-up and introduction video are at https://vimeo.com/271791959. This repository is the source: `ssh://git@ugreen-nas.tail824f98.ts.net:2222/usermac/Relational_String_Theory.git`.

**RST 2.0** adapted the convention for FileMaker Pro 26 and Claris's Agentic Development Kit (ADK). **RST 2.1** (December 2026) tightens the linking invariants, relationship graph hygiene, and add-as-needed agentic workflow after reviewing a live FileMaker 26 relationship graph.

---

## The Linking Rhythm (Three Rules)

You should be able to read a relationship predicate at a glance without decoding prefixes like `id_`, `pk_`, or `fk_`. Three rules give RST its rhythm.

### 1. Table Name = Primary Key (`tN`)

Base tables are created **on demand** as the solution grows—never pre-allocated as empty placeholder tables. Number them sequentially (`t1`, `t2`, `t3`, …) using `max(existing tN) + 1` with no gaps.

Every entity table's primary key field has the exact same name as its table:

- Table `t1` has primary key field `t1`.
- Table `t5` has primary key field `t5`.
- Table `t7` has primary key field `t7`.

A primary key is typically a `Number` field with auto-enter calculation `Get ( UUIDNumber )`, indexed `All`, unique, not empty, and modification prohibited. Set `overwriteExisting: true` (uncheck *Do not replace existing value*) so duplicating a record always mints a fresh UUID. Any other unique key strategy works as long as it follows the same naming rule.

### 2. Primary Key to Foreign Key (`tN = tN`, Always PK ↔ FK)

When one table links back to another, it stores the parent table's key in a field named after that parent table.

For example, table `t5` owns primary key `t5`. When table `t7` links back to `t5`, `t7` has a foreign key field named `t5`. The relationship predicate reads cleanly across both sides:

```text
t5::t5  =  t7::t5
(PK)       (FK)
```

RST 2.1 enforces two strict invariants on this rule:

1. **Foreign keys never hide in `dN` fields—even on a Globals table.**  
   If a session-globals table (for example, `t9`) holds an active record ID for `t6` or `t7` to link or filter against, that global field is named `t6` or `t7` (`t9::t7 = t7::t7`), never `d28` or `d35`. A `dN` field holds data or UI state, not a table key.
2. **One side is always the owning Primary Key (no FK-to-FK sibling shortcuts).**  
   On every `tN = tN` wire, one end must sit on a Table Occurrence (TO) of base table `tN` (its primary key) and the other end on the referencing table (its foreign key). Do not wire two child tables directly together FK-to-FK (for example, `t7::t1 = t4::t1` where neither table is `t1`). Chain through the owning parent occurrence (`t7 → t1 → t4`) so every key wire reflects true ownership.

### 3. The Universal Constant Field (`t0 = 1`)

`t0` is a field, never a table.

Every table carries `t0` as its first field (`Number`, always holding the numeral `1`). On data tables, `t0` auto-enters constant `1` with modification prohibited and indexing set to `All`. On a zero-record global-only session table, `t0` is a global `Number` initialized to `1` in the startup script.

Because every record in every table has `t0 = 1`, you get two clean tools without unindexed `×` Cartesian joins:

- **Constant join between any two tables:** `tA::t0 = tB::t0`.
- **Boolean-flag filter alongside a key predicate:** `t6::t6 = t7::t6  AND  t6::t0 = t7::d22` (`1 = flag`).

---

## From 200 Default Fields (1.22) to Add-As-Needed (2.1)

In the pre-ADK era, `FMDefaultFields.xml` (RST 1.22) stamped 200 pre-built fields (`t0`–`t21`, `d0`, `d1`–`d77`, and `*log` twins) onto every new table created in Manage Database. That was a practical starter kit for manual coding: a developer turned on whichever `tN` matched the table and left the rest waiting.

In the agentic age with ADK and the `filemaker` CLI, there is no reason to pre-populate unused `tN`, `dN`, or `*log` slots. Tables are created on demand, and each new data table starts with only the **13 mandatory baseline fields**—jumping straight from `d10` to `d21`—plus any foreign keys (`tM`) known right now:

1. `t0` — Constant `1` (required on every table).
2. `tN` — The table's own primary key (omitted only on a zero-key global-only session table).
3. `tM` — Only the foreign keys this table actually stores and links to (0 or more; add new `tM` fields later whenever a new relationship is added).
4. `d1`–`d10` — Creation and modification audit fields (**mandatory on every data table**, including join and child tables, so audit columns always sit at the exact same names everywhere; omitted only on a zero-record global-only session table where per-record stamps do not apply).
5. `d21` — Focus field (**mandatory on every entity table**).

At table creation, **stop at `d21`**. If a table only needs one data field right now, `d21` is enough. As development continues and new business data fields are needed, start at **`d22`**, then **`d23`**, sequentially with no gaps.

No `*log` twins are added unless a change explicitly asks for them.

### Reserved Helper Band (`d11`–`d20`): Keep the Gap, Skip by Default

The 10-slot band between `d10` and `d21` is **`d11`–`d20`**. In RST 2.1, **keep the number gap** so `d21` stays the universal Focus field across every table, old and new—but **do not create `d11`–`d20` up front**. Because unused slots are skipped during table creation, keeping the gap costs zero bloat.

When a table later needs internal or UI plumbing, create only the slot you need from `d11`–`d20` instead of mixing plumbing into business data at `d22+`:

- `d11` — Select / mark flag (`Number`, `1` when selected).
- `d12` — Stored Quick-Find search rollup calculation (or selected-items summary count).
- `d13` — Summary count of the table's primary key (`tN`).
- `d14` — Unstored UI / found-count helper calculation.
- `d15`–`d20` — Additional internal or UI helper calculations/summaries only (**never** business data, and **never** foreign keys).

---

## Field Bands

| Name | Role | Notes |
| --- | --- | --- |
| `t0` | Constant `1` | Field #1 on every table. Used for indexed constant joins and boolean-flag filters. |
| `t1`…`tN` | Table name & key | Primary key on its own table; foreign key on any table that references it. Add only the `tM` fields a table actually uses. |
| `d0` | Optional constant `"X"` | Off by default in 2.x. Historically used for constant joins or deletion marks. |
| `d1`–`d5` | Create audit | **Mandatory on all data tables.** `d1` Date, `d2` Time, `d3` Timestamp, `d4` Name, `d5` Account. Prohibit modification. |
| `d6`–`d10` | Modify audit | **Mandatory on all data tables.** `d6` Date, `d7` Time, `d8` Timestamp, `d9` Name, `d10` Account. Prohibit modification. |
| `d11`–`d20` | Internal & UI helpers | **Reserved, skipped at creation.** Add on demand only: `d11` mark `1`, `d12` search rollup / selected count, `d13` PK summary count, `d14` found-count/UI calc, `d15`–`d20` internal helpers only. Never business data and never foreign keys. |
| `d21` | Focus | **Mandatory on all entity tables.** The single field that says what a row is. Creation stops here until more data fields are needed. |
| `d22`… | Supporting data | Added on demand starting at `d22`, sequentially with no gaps. |
| `*log` | Change-log twin | Off by default in 2.x. Use `d1`–`d10` or a dedicated audit/history table instead of 100 twin columns. |

`d21` and up is how you tell what a table holds without hunting for a legend.

---

## Relationship Graph & Table Occurrence Group (TOG) Rules (2.1)

A clean naming convention loses its value if the graph itself is hard to read. RST 2.1 adds five practical rules for Anchor-Buoy TOGs:

- **Consistent Anchor-Buoy naming at every hop.**  
  The anchor TO for base table `tN` is named `tN`. Buoy TOs follow `<anchor>_…_<targetTable>_<role>` consistently—even on deeper multi-hop chains. Do not use role suffixes at depth 1 (like `t1_t6_runs`) and drop them for bare table codes at depth 3 (like `t1_t6_t7_shortlist_t2`).
- **Never overlap TO boxes on the canvas.**  
  Every TO placed via CLI or Manage Database must have non-overlapping coordinates and Anchor-Buoy color tinting. Overlapping boxes hide intermediate TOs and make relationship wires look like they plug into the wrong table.
- **Graph notes tell the story.**  
  Because `tN` and `dN` are opaque by design, place Relationship Graph notes (`graphNote` in the `filemaker` CLI) on the canvas to explain what each table and TOG represents.
- **Prune unreferenced buoys (and label cascade-delete buoys).**  
  Remove leftover buoys that nothing references so every box on the graph earns its keep. If a buoy exists purely to enforce schema `cascadeDelete` (with zero layout or script references), keep it and label that role in a graph note.
- **Document non-key filter joins explicitly.**  
  When a UI helper relationship filters on data values rather than keys (for example, matching a global category string to a value-list category column, `dN = dM`), label it as a filter join so it is never mistaken for a broken `tN = tN` key link.

---

## Where Human Meaning Lives (FileMaker 26 & ADK)

The developer name (`tN`, `dN`) never changes for copy edits. Meaning lives in the layers beside it:

| Layer | Where It Lives | Purpose |
| --- | --- | --- |
| Developer name | Schema (`tN`, `dN`) | Opaque, permanent identifier used by keys, relationships, scripts, calculations, and agents. |
| DDL field annotation | `options.aiAnnotation` / SaXML `<Annotation>` | Describes what the field is. Mandatory on **every** field in a table in FileMaker 26 so `GetTableDDL` never omits un-annotated fields. |
| Field display names | `options.displayNames` JSON | Labels read by `FieldDisplayNames`. Use Claris-reserved keys (`fm_common`, `fm_export`, `fm_sort`, `fm_table_view`) plus language keys (e.g., `en`, `es`, `de`, `fr`, `zh-CN`, `zh-TW`) with no `fm_` prefix. |
| Field comment | `comment` | Optional short human summary mirroring the annotation for quick browsing in Manage Database. |
| Persistent Data Store | Reverse-DNS keys (`org.<app>…`) | Shared UI labels, translations, and configuration—never `dN` names. |

### ADK Standards (`.adk/standards/`)

The `filemaker` CLI does not read `/Users/Shared/FileMaker/Shared/FMDefaultFields.xml`; `create:table` always creates an empty table and one table occurrence.

For ADK projects, put RST 2.1 in `.adk/standards/`:

- **`naming.md`** — States the `tN` table, primary/foreign key, `t0`, `dN` band, Anchor-Buoy TO, and metadata rules.
- **`patterns.md`** — Replaces ADK's baseline `## Creating a table` section in full so agents build tables with the RST 2.1 add-as-needed field set instead of ADK's default `ID` / `recCreateTimestamp` baseline.

`FMDefaultFields.xml` remains in this repository as the legacy RST 1.22 starter file for manual Manage Database work. See [README.md](README.md) for the short overview and [FMDefaultFields-and-ADK.md](FMDefaultFields-and-ADK.md) for `FMDefaultFields.xml`, `#_FMI_1` tags, and `duplicate:table`.

---

## Version History (`1.22` → `2.0` → `2.1`)

| Version | Era / Context | What Changed |
| --- | --- | --- |
| **1.22** | 2018 (Manual Manage Database) | `FMDefaultFields.xml` pre-stamped 200 fields (`t0`–`t21`, `d0`, `d1`–`d77`, and `*log` twins) on every new table. Meaning lived in field `comment` via `FieldComment ( Get ( FileName ) ; GetFieldName ( Self ) )` (credit to the HomeBase blog for the pattern). |
| **2.0** | 2026 (FileMaker 26 + ADK) | Dropped pre-stamped `*log` twins by default. Replaced comment-only labels with mandatory FileMaker 26 `aiAnnotation` and `displayNames` JSON. Moved convention rules to ADK `.adk/standards/`. |
| **2.1** | December 2026 (Graph & Agentic Refinements) | Reaffirmed the add-as-needed agentic workflow: tables created on demand, mandatory 13-field baseline on every data table (`t0`, `tN`, `d1`–`d10`, `d21`) plus needed `tM` FKs, stopping at `d21` until `d22+` is needed (never pre-populate unused `tN`/`dN`/`*log` fields). Kept `d11`–`d20` as a reserved, skipped-by-default internal/UI helper band with structured conventions. Tightened the linking rules: foreign keys never hide in `dN` (even on Globals tables), and every key wire must be PK ↔ FK (no FK-to-FK sibling shortcuts). Added TOG hygiene: consistent role suffixes at every hop, zero overlapping TO boxes, graph notes for every table/TOG, pruning/labeling unreferenced and cascade-delete buoys, and documenting non-key filter joins. |

---

Brian Ginn
