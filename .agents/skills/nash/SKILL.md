---
name: nash
description: "ナッシュ均衡ソルバー。零和対戦の最適混合戦略、選出最適化 (pkdx select)、メタ乖離分析 (pkdx meta-divergence) を提供する。最適選出・選出分布・構築メタ・使用率対最適等の質問時に使用。"
---

# pkdx Nash Adapter

Use the existing pkdx strategy-optimization workflow through Codex.

1. Resolve the repository root as three directories above this file.
2. Read `../../../.claude/skills/nash/SKILL.md` as the canonical workflow and load only referenced resources needed for the request.
3. Ignore the canonical `allowed-tools` field; use available Codex tools while following workspace and approval rules.
4. Translate shell examples to the active environment when needed. On Windows, account for the repository's WSL2 support when invoking `bin/pkdx`.
5. Preserve the canonical interpretation of selection and meta-divergence results.
