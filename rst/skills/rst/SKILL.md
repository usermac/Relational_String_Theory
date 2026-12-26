---
name: rst
description: >
  Relational String Theory (RST) 2.2 naming for Claris FileMaker: Table t0 first
  (position 0, 0-record global-only Session Globals), on-demand t1..tN data
  tables, t0=1 constant join, strict PK↔FK linking, mandatory 13-field baseline
  on data tables (t0, tN, d1–d10, d21), reserved skipped d11–d20, Manage Database
  signposts, pretty-printed displayNames JSON, TOG/canvas/graph-note rules, v26
  FieldAnnotation/FieldDisplayNames/PDS, and ADK standards + SaXML rules.
  Use when designing, building, or auditing an RST FileMaker file or running /rst.
---

# Relational String Theory 2.2

Opaque, permanent **developer** names (`t0`, `t1`…`tN`, `dN`). Human meaning lives beside the name — in Table comments, FileMaker 26 DDL annotations, pretty-printed display-name JSON, Field comments, Relationship Graph notes, or the Persistent Data Store — never in the field name.

- **Specification & source:** `https://github.com/usermac/Relational_String_Theory` (Codeberg mirror: `https://codeberg.org/usermac/Relational_String_Theory`) (`RST-2.2.md`, `README.md`, `FMDefaultFields-and-ADK.md`, legacy 1.22 `FMDefaultFields.xml`)

**Legacy XML note:** `FMDefaultFields.xml` (root `FMDefaultFields`, 200 fields; FM 17 used `DefaultFields.xml` / `FMDefaultItems`) is strictly the legacy **RST 1.22** starter file for manual Manage Database work. It is **not** SaXML (never feed it to `FMUpgradeTool`), and ADK's `filemaker` CLI ignores it — **never pre-populate 200 fields in agentic builds**.

For ADK `filemaker` CLI work, load **`fm-cli`** and resolve **`adk standards`**. To enable the full Claris ADK standards pack (`adk standards use rst`), install `rst-filemaker-standards@relational-string-theory` from the repository marketplace (`claude plugin marketplace add https://github.com/usermac/Relational_String_Theory.git`).

## Allocator, Table `t0` First & Data-Table Baseline (13 Mandatory Fields + Needed `tM` FKs)

The model **never invents** `tN` / `dN` / catalog ids / UUIDs. Allocate from the file manifest or latest read/export:

1. **Table `t0` first (`position: 0`, Session Globals):** Every greenfield RST file starts with base table **`t0`** at **`position: 0`** (`0` stored records, every field `global: true`; in FileMaker Pro, rename the starter table created with the file to `t0`). Starts lean with `t0::t0` (`Number`, `global: true`, initialized to `1` in `Startup`), adding global `t0::tM` active-record FKs and global `t0::d21+` session/UI fields on demand with no gaps (omits `d1`–`d10` audit stamps). Static/clone-proof app config and UI label packs live in FileMaker 26 PDS (`org.<app>…`); mutable persistent records live in `t1+`.
2. **Data tables created on demand (`t1`, `t2`, …):** Allocate `max(existing t1..tN) + 1` in that data file (start at `t1` after `t0`). Never pre-allocate empty placeholder tables; no gaps.
3. **Field `t0` on every table:** On table `t0`, `t0::t0` is a global `Number` initialized to `1` in the startup script. On every data table (`t1+`), `tN::t0` is `Number`, auto-enter constant `1`, `prohibitModification: true`, indexed `All`.
4. **Primary key = table name (`t1+`):** Table `t4` owns PK field `t4` (`Number`, auto-enter `Get ( UUIDNumber )`, `prohibitModification: true`, `alwaysEvaluate: true`, **`overwriteExisting: true`** so `Duplicate Record` mints a fresh UUID, indexed `All`, `primaryKey: true`, strict `notEmpty` + `unique`). Omitted on `0`-record global-only `t0`.
5. **Foreign keys = referenced parent table name (`tM`):** Add only the `tM` fields this table actually stores and links to (add more later when new relationships are added). **Never store a foreign key in a `dN` field — even on Table `t0`** (`t0::t7`, never `t0::d28`).
6. **`d1`–`d10` create/modify audit fields:** **Mandatory on every data table (`t1+`)** (including join and child tables) so audit columns always sit at the exact same names everywhere. All `prohibitModification: true`. Omitted on `0`-record global-only `t0`.
7. **`d11`–`d20` internal/UI helper band:** **Keep the number gap, skip at table creation.** Add slots only on demand (`d11` select/mark `1`, `d12` Quick-Find search rollup or selected count, `d13` PK summary count, `d14` found-count/UI calc, `d15`–`d20` internal/UI helpers only — never business data, never foreign keys).
8. **`d21` Focus field:** **Mandatory on every data table (`t1+`).** At data-table creation, **stop at `d21`** until more business data fields are needed; then allocate `d22`, `d23`, … sequentially with no gaps. (On `t0`, `d21+` are allocated on demand as session globals.)
9. **`*log` twins and `d0` (`"X"`):** **Off by default** unless explicitly requested.
10. **Catalog member `id` / UUID (SaXML generate/patch):** Copy from export for existing objects; for new objects in `generateDBFile`, assign next-free id in that catalog's namespace. After generate, re-export and record real ids/UUIDs in the manifest.

## Tables & Field Bands

| Name | Role | Creation Rule |
|------|------|---------------|
| Table `t0` | Session Globals table (`position: 0`) | **Mandatory first table** in greenfield RST files. `0` stored records, all fields `global: true` (`t0::t0 = 1`, on-demand `t0::tM` FKs & `t0::d21+` globals; omits `d1`–`d10`). |
| Tables `t1`…`tN` | Entity & data tables | Created on demand starting at `t1`, sequentially with no gaps. |
| Field `t0` | Constant `1` | Required on every table (`global: true` init `1` on `t0`; auto-enter `1` indexed `All` on `t1+`). |
| Fields `t1`…`tN` | PK & FK | PK on its own table (`t1`–`tN`); FK on any table (including `t0`) that references it. Add only needed `tM` FKs. |
| `tNlog` / `*log` | Change-log twin | **Off by default** in 2.x. Use `d1`–`d10` or a separate audit/history table. |
| `d0` | Optional constant `"X"` | **Off by default** in 2.x. |
| `d1`–`d5` | Create audit (date, time, timestamp, name, account) | **Mandatory on all data tables (`t1+`).** Prohibit modification. Omitted on `t0`. |
| `d6`–`d10` | Modify audit (date, time, timestamp, name, account) | **Mandatory on all data tables (`t1+`).** Prohibit modification. Omitted on `t0`. |
| `d11`–`d20` | Internal/UI helpers (`d11` mark `1`, `d12` search rollup / selected count, `d13` PK summary count, `d14` found-count/UI calc) | **Reserved, skipped at creation.** Add on demand only. Never business data, never FKs. |
| `d21` | **Focus** — what a row is | **Mandatory on all data tables (`t1+`).** Stop here until `d22+` is needed. (On `t0`, first non-key global slot, added on demand.) |
| `d22`… | Supporting data / additional globals | Added on demand starting at `d22`, sequentially with no gaps. |

## Linking & Relationship Graph (2.2)

- **Strict `PK ↔ FK` predicate:** Every key relationship reads `parent::tN = child::tN`. Both sides share field name `tN`, and **one side must always sit on a TO of base table `tN` (its owning PK)**.
  - **No FK-to-FK sibling shortcuts:** Never wire `t7::t1 = t4::t1` where neither table is `t1`; chain through the owning parent occurrence (`t7 → t1 → t4`).
  - **No `dN = tN` key joins:** Never hide a foreign key in a `dN` field, even on Table `t0` (`t0::t7 = t7::t7`, never `t0::d28 = t7::t7`).
- **Constant & filter joins:** `tN::t0 = t0::t0` or `tA::t0 = tB::t0` gives a symmetrical `1 = 1` join without unindexed `×` Cartesian joins; `t0 = dN` filters boolean `1` flags alongside a key predicate.
- **Anchor-Buoy TOGs:** Anchor TO matches its base table (`t0`, `t1`, … `tN`). Buoy TOs keep consistent `<anchor>_…_<targetTable>_<role>` role suffixes **at every hop** (e.g., `t0_t8_values`; do not drop `_<role>` on deeper chains). Never join across separate TOGs.
- **Zero overlapping TO boxes:** Every TO placed via CLI or Manage Database must have non-overlapping coordinates and Anchor-Buoy color tinting.
- **Graph notes tell the story:** Place a top-left file-wide **RST 2.2 legend `graphNote`** (naming RST 2.2, `Manage Database > Fields > Advanced...`, the `Options / Comments / Advanced` header toggle, and `https://codeberg.org/usermac/Relational_String_Theory`) plus Relationship Graph notes (`graphNote` in `filemaker` CLI) documenting every table and TOG — plus any `cascadeDelete`-only buoy (0 layout/script refs) and any intentional non-key filter join (`dN = dM`).
- **Prune unreferenced buoys:** Remove leftover buoy TOs that have zero layout/script/calc references and no `cascadeDelete`.

## Meaning & Manage Database Signposts (v26)

| Layer | Where |
|-------|-------|
| Developer name | RST `t0`, `t1`…`tN` / `dN` (stable, never renamed for copy) |
| Table comment (`Tables` tab) | `table.description` — on `t0` (Row 1): `Session Globals \| RST 2.2 — See Fields > Advanced... (click header to toggle) \| https://codeberg.org/usermac/Relational_String_Theory`; on `t1+`: `<Entity Name> — RST 2.2 (field labels & JSON in Fields > Advanced...)` |
| DDL annotation | `options.aiAnnotation` / SaXML `<Annotation>` — **mandatory on every field in a table (`t0` included)** (in FM 26, once any field in a table has an annotation, `GetTableDDL` omits un-annotated fields in that table) |
| End-user label | `options.displayNames` JSON: Claris-reserved keys (`fm_common`, `fm_export`, `fm_sort`, `fm_table_view`) plus language keys (`en`, `es`, `de`, `fr`, `zh-CN`, `zh-TW`) that must not start with `fm_`. Always pretty-format multiline (`Let` + 2-space-indented aligned `JSONSetElement` rows) using `\r` (not `\n`) line breaks in `filemaker` CLI / SaXML |
| Field comment (`Fields` tab) | On Field `t0` (Row 1 of every table): `Constant 1 \| RST 2.2 — See Advanced... (or click Options/Comments/Advanced header) \| https://codeberg.org/usermac/Relational_String_Theory`. On all other fields: short human summary mirroring `aiAnnotation` for Manage Database browsing (never add dummy sentinel fields) |
| Graph legend (`Relationships` tab) | Top-left `graphNote` banner naming RST 2.2, `Manage Database > Fields > Advanced...` (+ header toggle), and `https://codeberg.org/usermac/Relational_String_Theory`, alongside per-table/TOG notes |
| Persistent Data Store | Reverse-DNS `org.<app>.…` — clone-proof app config, UI label packs, dictionaries, and bundles; never `dN` names |

## ADK Standards & Other Object Classes

ADK projects enforce RST 2.2 through the **`rst` ADK standards pack** (`adk standards use rst`) or project-local `.adk/standards/`:
- **`naming.md`** — Table `t0` first (`position: 0`, Session Globals), `t1`…`tN` tables, `t0 = 1`, PK/FK rules, `dN` bands, Anchor-Buoy TOs, Manage Database signposts, and FM 26 metadata (`aiAnnotation` + pretty-printed `displayNames` JSON).
- **`patterns.md`** — Replaces ADK's baseline `## Blank layout` and `## Creating a table` sections in full with Table `t0` first + the 13-field `t1+` baseline + on-demand field rules.

| Object | Pattern | Notes |
|--------|---------|-------|
| Session Globals table | `t0` (`position: 0`) | Always first table (`0` records, all fields `global: true`) |
| Data base table | `t1`…`tN` | On demand, sequential with no gaps (in data file for separated UI/Data builds) |
| Local anchor TO | `t0`, `t1`…`tN` | Same name as base table |
| Buoy TO | `<anchor>_…_<targetTable>_<role>` | Consistent role suffix at every hop; color-tinted; non-overlapping |
| UI-file TO (separated builds) | `tN` or `tN_<role>` | Resolves through External Data Source; no schema objects in UI file |
| Value list | `vl_tN_dN` or descriptive `vl_<Role>` | Do not encode item labels in VL name |
| PDS | Reverse-DNS `org.<app>.…` | Clone-proof static config & UI label packs; never `dN` names |
| Layout (context) | `_CTX_t0`, `_CTX_t1`…`_CTX_tN` | Hidden 0-object layout per base table on anchor TO |
| Layout (interactive) | Clear user-facing name or web-viewer shell | Single-file ADK apps may mix native FM layouts with scoped web viewers |
| Layout (print) | `Print_<tN>` | Print/PDF layouts |

## Brownfield

Existing non-RST names in legacy files stay as they are. Address them through a **manifest**: `(file, name) → catalog id, UUID, RST-equivalent if any`.

- New objects in that file follow RST 2.2.
- Do not rename a live legacy field to `d21` as a "cleanup PR."

## Lint (fail the PR)

Full assertions: [references/lint.md](./references/lint.md). Minimum:

- Greenfield file has Table `t0` first (`position: 0`, `0` records, every field `global: true`, `t0::t0` initialized to `1` in `Startup`, omits `d1`–`d10`)
- Data table names match `^t[1-9][0-9]*$`, sequential from `t1` with no gaps
- PK field name equals table name (`overwriteExisting: true`) on `t1+`
- Every data table (`t1+`) has `t0`, mandatory `d1`–`d10`, and `d21` (skip `d11`–`d20` at creation)
- Foreign keys never hidden in `dN` (even on `t0`)
- Every key wire is `PK ↔ FK` (no FK-to-FK sibling shortcuts)
- Zero overlapping TO boxes; top-left RST 2.2 legend `graphNote` + `graphNote` entries document tables/TOGs
- Manage Database signposts populated: `t0`/`t1+` table `description` comments, `t0` field comment banner on every table, short mirrored `comment` on other fields
- Every field in a v26 table (`t0` included) has non-empty `aiAnnotation` and pretty-printed `\r` `displayNames` JSON
- No new `*log` field unless the PR asked for it
- New names are unique in-file (case-insensitive, FileMaker rule)
