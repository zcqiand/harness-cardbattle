# harness-cardbattle

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

Companion repo for the book *Harness Engineering: Getting Started with Codex AI Game Development* (xr-know-022) — a Godot card-battle game where settlement auditing IS the battle.

| Field | Value |
|---|---|
| Bound chapters | ch11 Card battle / ch15 Strategic AI opponent (v2) |
| Tech stack | GDScript (Godot 4.7, pinned in `version-lock.json`) + JSON card contracts |
| Status | Implemented (2026-11-19; 11 suites, 610 checks all green; the web-only five-piece set deployed on 5311 following the harness-jumper shape) |

## Gameplay

Pick a deck (aggro / control / midrange) and an AI opponent strategy (aggressive / greedy) to start. Both heroes begin with 30 health; hands refill each turn and costs grow with the turn count. Play contract cards from `data/cards/core_set.json` (five effect types: damage / heal / shield / attack boost / draw) to accumulate advantage; when heroes attack, they trade damage based on current attack, and whoever hits zero first loses. The global random stream is seeded: same seed plus same actions always reproduces the same game.

## Highlight: settlement auditing IS the battle

Every settlement step of every card play (draw / resolve effect / lose health / death / turn advance) is written into the game ledger; at game end, the auditor independently replays the entire game from scratch and reconciles — if the ledger doesn't match (no matter which step was tampered with), that run's result is void and the audit reports `ok=false`. **A result only counts when reconciliation passes**, and the scorebook (`user://` browser-side storage) accepts only audit-passing wins.

## Local testing

```bash
"D:/qiand-life/3-resources/8-ego/software/godot/Godot_v4.7-stable_win64_console.exe" --headless --path . --script res://tests/test_runner.gd
```

## Deployment

Web-only variant (tag push → Godot headless exports static artifacts → nginx:alpine container); the five-piece set follows the harness-jumper shape, on port 5311 / `https://hcardbattle.xiangru.uk`. See `deploy/harness-cardbattle.sh` and `.github/workflows/ci.yml` for details.

See [CLAUDE.md](CLAUDE.md) for engineering discipline.

## Companion Books and Chapter Mapping

> When this case repo is later adopted by other books, add a new book subsection under this section.

### Book 1: *Harness Engineering: Getting Started with Codex AI Game Development*

- Book: xr-know-022; code blocks in the body text of chapters 11, 15, and 17 carry `source=` anchors bound to this repo
- Companion version: `v0.1.5-20261120` (frozen tag in the registry; the code follows this tag)

| Ch | Chapter title | Source files |
| :--- | :--- | :--- |
| 11 | Card battle | `scripts/menu_view.gd` + `scripts/battle_view.gd` + `scripts/core/battle.gd` + `scripts/core/cards.gd` + `scripts/core/effects.gd` + `scripts/core/ledger.gd` + `scripts/core/turn_machine.gd` + `scripts/core/rng.gd` + `scripts/result_view.gd` + `scripts/scorebook.gd` + `scripts/file_storage.gd` |
| 15 | Strategic AI opponent | `scripts/menu_view.gd` + `scripts/core/opponent.gd` + `scripts/core/auditor.gd` + `scripts/result_view.gd` |
| 17 | Capstone project | `scripts/core/opponent.gd` + `scripts/core/auditor.gd` |
