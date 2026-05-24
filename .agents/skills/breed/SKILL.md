---
name: breed
description: "ポケモン育成シミュレーション。性格・特性・持ち物・技・努力値を対話的に設定し、Lv50実数値を算出する。育成したい・実数値計算・努力値配分等の質問時に使用。"
---

# pkdx Breed Adapter

Use the existing pkdx training workflow through Codex.

1. Resolve the repository root as three directories above this file.
2. Read `../../../.claude/skills/breed/SKILL.md` as the canonical workflow and load only referenced resources needed for the request.
3. Ignore the canonical `allowed-tools` field; use available Codex tools while following workspace and approval rules.
4. Translate shell examples to the active environment when needed. On Windows, account for the repository's WSL2 support when invoking `bin/pkdx`.
5. Preserve the canonical output and `box/` storage conventions.
