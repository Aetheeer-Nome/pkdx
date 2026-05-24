---
name: blog
description: "サイト記事・設定のメンテナンス。新規ブログ記事の作成、公開/非公開切替、frontmatter 編集、記事削除、記事一覧表示、メンバー画像追加・差し替え、構築記事の本文編集、サイト設定変更を対話的に行う。記事管理・ブログ管理・本文編集・サイト名変更・公開切替などの際に使用。"
---

# pkdx Blog Adapter

Use the existing pkdx blog and site-maintenance workflow through Codex.

1. Resolve the repository root as three directories above this file.
2. Read `../../../.claude/skills/blog/SKILL.md` as the canonical workflow and load only referenced resources needed for the request.
3. Ignore the canonical `allowed-tools` field; use available Codex tools while following workspace and approval rules.
4. Translate shell examples to the active environment when needed. On Windows, account for the repository's WSL2 support when invoking `bin/pkdx`.
5. Preserve the canonical publication checks and `box/` storage conventions.
