---
name: calc
description: "ダメージ計算。攻撃側・防御側・技名を指定し、特性・持ち物・天候込みのダメージ乱数表を出力する。ダメージ計算・ダメ計・何発で落ちる等の質問時に使用。"
---

# pkdx Damage Calculator Adapter

Use the existing pkdx damage-calculation workflow through Codex.

1. Resolve the repository root as three directories above this file.
2. Read `../../../.claude/skills/calc/SKILL.md` as the canonical workflow and load only referenced resources needed for the request.
3. Ignore the canonical `allowed-tools` field; use available Codex tools while following workspace and approval rules.
4. Translate shell examples to the active environment when needed. On Windows, account for the repository's WSL2 support when invoking `bin/pkdx`.
5. Preserve the canonical output and `box/` storage conventions.
