# RST 2.2 lint assertions

Fail a PR that introduces a **new** object violating these. Do not fail brownfield objects that predate RST; those are manifest entries.

Check **names** in SaXML `name=` attributes, `filemaker` CLI reads, and PDS `name=`. FileMaker name match is case-insensitive.

## Tables and fields (data file / single-file ADK app)

| ID | Assertion | How |
|----|-----------|-----|
| R0 | Greenfield file starts with Table `t0` at `position: 0` (`0` stored records, every field `global=True`, `t0::t0` initialized to `1` in `Startup`, omits `d1`–`d10`; static clone-proof app config lives in PDS) | `BaseTableCatalog` / `read:table` |
| R1 | Data base table names match `^t[1-9][0-9]*$` (allocated on demand starting at `t1`, no placeholder tables) | `BaseTable/@name` |
| R2 | Table numbers unique and sequential (`t0`, then `t1`…`tN` with no gaps) | set of N from `tN` |
| R3 | PK field exists on every data table (`t1+`), same name as the table, `Number`, `Get ( UUIDNumber )` with `overwriteExisting=True` (omitted on `0`-record global-only `t0`) | `FieldsForTables` → that table |
| R4 | Every data table (`t1+`) has `t0` (`Number`, auto-enter `1`), mandatory `d1`–`d10` audit fields (`prohibitModification=True`), and `d21` Focus | required on data tables `t1+` |
| R5 | New fields match `^d[0-9]+$` or are `t0` / a declared PK or FK `^t[1-9][0-9]*$` | |
| R6 | `d11`–`d20` skipped at creation; when added on demand, only internal/UI helpers — never business data, and **never foreign keys in `dN` on any table (`t0` globals included)** | band table in SKILL.md |
| R7 | No new field named `*log` unless the PR text asked for a log twin | default off |
| R8 | **Every** field in a v26 table (`t0` included) has non-empty `Annotation` / `aiAnnotation` (so `GetTableDDL` omits nothing), enabled pretty-printed multiline `DisplayNames` JSON (`fm_*` reserved keys + non-`fm_` language keys, `\r` line breaks via CLI), and Manage Database signposts: `t0`/`t1+` table `description`, `t0` field comment banner (`RST 2.2 — See Advanced...` + Codeberg URL) on every table, and short mirrored `comment` on other fields | v26 meaning layer |
| R9 | Field names unique per table, case-insensitive | |

## Graph

| ID | Assertion | How |
|----|-----------|-----|
| G1 | Default anchor TO for table `t0` is `t0`, and for `tN` is `tN` | TableOccurrenceCatalog |
| G2 | Every key relationship predicate is `PK ↔ FK`: `tN = tN` where one side sits on a TO of base table `tN` (fail `dN = tN` key predicates and FK-to-FK sibling shortcuts) | RelationshipCatalog |
| G3 | UI-file TOs that target data-file tables go through ExternalDataSource, not a local BaseTable (when UI/Data separation is active) | TO type / DS ref |
| G4 | Buoy TOs use consistent `<anchor>_…_<targetTable>_<role>` naming at every hop (e.g., `t0_t8_values`); prune unreferenced buoys that lack `cascadeDelete` | TableOccurrenceCatalog + ref scan |
| G5 | Zero overlapping TO `CoordRect` boxes on the relationship graph canvas; buoys carry Anchor-Buoy color tinting | TableOccurrenceCatalog |
| G6 | Top-left RST 2.2 legend `graphNote` (pointing to `Fields > Advanced...` + Codeberg URL) plus `graphNote` entries documenting every table and TOG, any `cascadeDelete`-only buoy, and any intentional non-key filter join (`dN = dM`) | GraphNoteCatalog |

## Separation and files

| ID | Assertion |
|----|-----------|
| S1 | New `BaseTable` / `Field` / data-file `Relationship` not added in the UI file (when UI/Data separation is active) |
| S2 | New interactive layout is not a native field grid; print layouts may be native (when UI/Data separation is active) |
| S3 | PDS names for screens/libraries/static config are reverse-DNS, not RST `dN` |

## Identity

| ID | Assertion |
|----|-----------|
| I1 | Existing objects: UUID and catalog id copied from latest export/manifest, not invented |
| I2 | New objects in generate input: ids allocated; UUIDs may be placeholder and **must be replaced from re-export** before any patch targets them |
| I3 | Manifest updated after every successful generate or patch |

## 1.22 leftovers (warn, do not auto-fail)

- `DefaultFields.xml` / `FMDefaultItems` in a generate path
- Placeholder calc `FieldComment ( Get ( FileName ) ; GetFieldName ( Self ) )` on `d21` (legal, prefer DisplayNames)
- `t0log`…`d21log` present on a new table
- Pre-populated unused `tN` / `dN` slots from `FMDefaultFields.xml` in an ADK build
