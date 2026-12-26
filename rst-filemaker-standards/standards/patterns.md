# Relational String Theory (RST) 2.2 — Design Patterns

These sections replace the corresponding sections in the universal FileMaker baseline (`filemaker-standards`). Any baseline section not repeated here remains in effect. Source specification: `https://codeberg.org/usermac/Relational_String_Theory`.

## Blank layout

Every base table (`t0`, `t1`, … `tN`) has one hidden, zero-object layout named `_CTX_t0`, `_CTX_t1`, … `_CTX_tN` bound to its anchor Table Occurrence (`t0`, `t1`, … `tN`) with `hidden: true` (excluded from the Layouts menu).

Scripts that create, find, update, or loop over records switch to `_CTX_tN` (often in an offscreen or transactional context) so script execution never trips UI triggers, portals, or web viewers on interactive layouts. Keep `_CTX_tN` strictly empty — zero fields, zero objects, zero script triggers.

## Creating a table

Never pre-populate 200 fields from legacy `FMDefaultFields.xml` in ADK builds. Build tables on demand in this exact order, whether or not the request lists every item:

1. **Table `t0` first (`position: 0`, Session Globals):**
   - In every greenfield file, create `t0` at `position: 0` with `0` stored records, `description: "Session Globals | RST 2.2 — See Fields > Advanced... (click header to toggle) | https://codeberg.org/usermac/Relational_String_Theory"`, and anchor TO `t0` placed cleanly on the Relationship Graph.
   - Create `t0::t0` (`number`, `options.global: true`, initialized to `"1"` and re-asserted in `Startup`) with `comment: "Constant 1 | RST 2.2 — See Advanced... (or click Options/Comments/Advanced header) | https://codeberg.org/usermac/Relational_String_Theory"`.
   - Add global active-record foreign keys (`t0::tM`, `number`, `options.global: true`) and session/UI globals (`t0::d21`, `d22`, … `options.global: true`) only as needed, with no gaps. Omit `d1`–`d10`.
   - Give every field on `t0` a non-empty `options.aiAnnotation`, a pretty-formatted multiline `options.displayNames` JSON calculation (using `\r` line breaks via `filemaker` CLI), and a short mirrored `comment` (keeping the RST 2.2 banner on `t0::t0`).
   - Create hidden blank layout `_CTX_t0` on `t0`.
   - Place a top-left file-wide **RST 2.2 legend `graphNote`** (naming RST 2.2, `Manage Database > Fields > Advanced...`, the `Options / Comments / Advanced` header toggle, and `https://codeberg.org/usermac/Relational_String_Theory`), plus a `graphNote` above the `t0` TOG.

2. **On-demand data tables (`t1`, `t2`, … sequential with no gaps):**
   - Allocate `tN` as `max(existing t1..tN) + 1` (starting at `t1`) with `description: "<Entity Name> — RST 2.2 (field labels & JSON in Fields > Advanced...)"`.
   - Place anchor TO `tN` on the Relationship Graph with non-overlapping bounds and Anchor-Buoy color tinting.
   - Create the **13 mandatory RST 2.2 baseline fields** (plus only the `tM` foreign keys this table actually links to right now), skipping `d11`–`d20`:
     1. `t0` — `number`, auto-enter constant `"1"`, `prohibitModification: true`, `indexing: "all"`, `comment: "Constant 1 | RST 2.2 — See Advanced... (or click Options/Comments/Advanced header) | https://codeberg.org/usermac/Relational_String_Theory"`.
     2. `tN` — `number`, `options.primaryKey: true`, auto-enter calc `Get ( UUIDNumber )` (`alwaysEvaluate: true`, `overwriteExisting: true`, `prohibitModification: true`), `indexing: "all"`, validation `notEmpty: true`, `unique: true`, `strict: true`.
     3. `tM` (0 or more) — `number`, `indexing: "all"`, one per referenced parent table `tM` (linked `tM::tM = tN::tM`).
     4. `d1`–`d5` — Create audit (`creationDate`, `creationTime`, `creationTimestamp`, `creatorName`, `creatorAccount`), all `prohibitModification: true`.
     5. `d6`–`d10` — Modify audit (`modificationDate`, `modificationTime`, `modificationTimestamp`, `modifierName`, `modifierAccount`), all `prohibitModification: true`.
     6. `d21` — Focus field (primary human label for the row, tagged `RST_Focus`). Stop at `d21` unless additional business fields (`d22`, `d23`, …) are required immediately.
   - Give **every** field on `tN` a non-empty `options.aiAnnotation`, an enabled pretty-formatted multiline `options.displayNames` JSON calculation (`fm_common`, `fm_table_view`, `fm_sort`, `fm_export` plus ISO language keys, using `\r` line breaks via `filemaker` CLI), and a short mirrored `comment` (keeping the RST 2.2 banner on `tN::t0`).
   - Create hidden blank layout `_CTX_tN` on `tN`.
   - Place a `graphNote` on the Relationship Graph documenting what `tN` and its buoys represent.
   - Report to the user in one sentence what was created and any open choice settled (`SKILL.md` §5).
