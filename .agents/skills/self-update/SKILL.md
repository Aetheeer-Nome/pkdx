---
name: self-update
description: "pkdxを最新版に更新する。構築・育成データを保護しながらスキルやCLIツールを安全にアップデートする。更新したい・アップデート・最新にしたい時に使用。"
---

# pkdx Self Update Adapter

Use the existing pkdx update workflow through Codex.

1. Resolve the repository root as three directories above this file.
2. Read `../../../.claude/skills/self-update/SKILL.md` as the canonical workflow and load only referenced resources needed for the request.
3. Ignore the canonical `allowed-tools` field; use available Codex tools while following workspace and approval rules.
4. Translate shell examples to the active environment when needed.
5. Retain the canonical safeguards for user data and obtain confirmation before update operations that may alter user-managed content.
