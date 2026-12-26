# Relational String Theory (RST) 2.2 — Standards Pack & `/rst` Skill

An independent, open-source community plugin and Claris ADK standards pack by Brian Ginn that works with Claris FileMaker (not affiliated with, sponsored by, or endorsed by Claris International Inc.).

## What's Included

- **`standards/naming.md` & `standards/patterns.md`** — Claris ADK standards pack (`pack: "rst"`): Table `t0` first (`position: 0`, Session Globals), on-demand `t1`…`tN` data tables, 13-field baseline (`t0`, `tN`, `d1`–`d10`, `d21`), strict `PK ↔ FK` predicates, Manage Database three-tab signposts, and pretty-formatted multiline `displayNames` JSON (`\r` line breaks).
- **`skills/rst/SKILL.md` & `skills/rst/references/lint.md`** — Portable `/rst` skill and PR lint assertions for Claude Code, Google Antigravity, and OpenAI Codex.
- **`assets/icon.png`** — `1024×1024` plugin icon.

## Install

### Google Antigravity (`agy`)

```bash
agy plugin install https://github.com/usermac/Relational_String_Theory/tree/master/rst-filemaker-standards
```

### Claude Code & Claris ADK (`adk standards use rst`)

```bash
claude plugin marketplace add https://github.com/usermac/Relational_String_Theory.git
claude plugin install rst-filemaker-standards@relational-string-theory
adk standards use rst
```

### OpenAI Codex / `SKILL.md` Agents

```bash
npx codex-marketplace add usermac/Relational_String_Theory/rst-filemaker-standards --plugin
```

## Specification & License

- Full specification: https://github.com/usermac/Relational_String_Theory
- Official Claude Plugin Directory listing: https://claude.ai/customize/plugins/id/7646aacd-6a18-4e43-904d-4dca73582be5%40anthropic-plugin-directory?via=directory
- License: MIT
