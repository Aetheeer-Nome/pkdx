---
name: team-builder
description: "対戦用ポケモン構築支援（シングル/ダブル対応）。軸ポケモンからタイプ補完・メタ分析・選出パターンまでガイドする。構築したい・パーティを組みたい・チーム作成時に使用。"
---

# pkdx Team Builder Adapter

Use the existing pkdx team-building workflow through Codex.

1. Resolve the repository root as three directories above this file.
2. Read `../../../.claude/skills/team-builder/SKILL.md` as the canonical workflow and load only referenced resources needed for the request.
3. Ignore the canonical `allowed-tools` field; use available Codex tools while following workspace and approval rules.
4. Translate shell examples to the active environment when needed. On Windows, account for the repository's WSL2 support when invoking `bin/pkdx`.
5. Preserve the canonical output and `box/` storage conventions.
