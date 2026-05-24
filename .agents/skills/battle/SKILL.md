---
name: battle
description: "対戦中の高速応答モード。calc skillを事前ロードし、ダメ計とメモのラベル付き入力のみを最短で処理する。対戦中・バトル中・実戦中・対戦が始まる等の発話時に使用。"
---

# pkdx Battle Adapter

Use the existing pkdx battle workflow through Codex.

1. Resolve the repository root as three directories above this file.
2. Read `../../../.claude/skills/battle/SKILL.md` as the canonical workflow and load only referenced resources needed for the request.
3. Ignore the canonical `allowed-tools` field; use available Codex tools while following workspace and approval rules.
4. Translate shell examples to the active environment when needed. On Windows, account for the repository's WSL2 support when invoking `bin/pkdx`.
5. Preserve the canonical output and `box/` storage conventions.
