---
name: github-actions-claude
description: >
  任意のリポジトリに Claude Code 用 GitHub Actions ワークフローを設置するスキル。
  PR自動レビュー・@claudeメンション対応・CI失敗時の自動修正の3つを設置する。
  CLAUDE_CODE_OAUTH_TOKEN を使うためサブスクリプション内（従量課金なし）で動作する。
  「GitHub Actionsを設定したい」「PRレビューを自動化したい」「CI自動修正を設定したい」
  「claude-pr-review.yml を作りたい」「@claude メンションを使いたい」と言われたら必ずこのスキルを使うこと。
---

# GitHub Actions Claude ワークフロー設置

## 前提条件（1回だけ）

```bash
# 1. OAuthトークンを生成（1年間有効）
claude setup-token
# → 表示されたトークンをコピー（チャットには絶対貼らない）

# 2. GitHub Secrets に登録
# リポジトリの Settings → Secrets → Actions → New repository secret
# Name: CLAUDE_CODE_OAUTH_TOKEN
# Value: コピーしたトークン

# 3. Claude Code GitHub App をインストール
# https://github.com/apps/claude → Install → リポジトリを選択
```

> ⚠️ トークンを誰かに見せたり、チャットに貼った場合は即座に失効させること。
> https://claude.ai/account のセッション管理から削除できる。

---

## 設置するワークフロー（3つ）

### 1. claude-pr-review.yml — PR作成時に自動レビュー投稿

```yaml
# .github/workflows/claude-pr-review.yml
name: Claude PR Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write
  id-token: write

jobs:
  review:
    if: |
      !github.event.pull_request.draft &&
      github.actor != 'claude[bot]'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@v1
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          claude_args: "--max-turns 5 --allowedTools Bash(gh *)"
          prompt: |
            PR #${{ github.event.pull_request.number }} のレビューを以下の手順で行ってください。

            1. `gh pr diff ${{ github.event.pull_request.number }}` で差分を取得する
            2. 差分を確認し、セキュリティ・バグ・コード品質の問題があればまとめる
            3. `gh pr comment ${{ github.event.pull_request.number }} --body "..."` でレビュー結果を1つのコメントとして投稿する

            レビュー観点：セキュリティ（認証漏れ・SQLインジェクション）、バグ、N+1クエリ、バリデーション不足
            問題がない場合も「問題なし」のコメントを投稿すること。
```

### 2. claude-assist.yml — @claudeメンションへの自動対応

```yaml
# .github/workflows/claude-assist.yml
name: Claude Assistant

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

permissions:
  contents: write
  pull-requests: write
  issues: write
  id-token: write

jobs:
  assist:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: anthropics/claude-code-action@v1
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          claude_args: >
            --allowedTools "Edit,Write,Read,Bash(git *),Bash(gh *),Bash(npm *),Bash(npx *)"
            --max-turns 20
```

使い方の例：
- `@claude このレビュー指摘を修正して`
- `@claude テストを追加して`
- `@claude N+1クエリを修正して`

### 3. claude-ci-fix.yml — CI失敗時の自動修正

```yaml
# .github/workflows/claude-ci-fix.yml
name: Auto Fix CI Failure

on:
  workflow_run:
    workflows: ["CI"]  # ← 既存のCIワークフロー名に合わせる
    types: [completed]

permissions:
  contents: write
  pull-requests: write
  id-token: write

jobs:
  auto-fix:
    if: |
      github.event.workflow_run.conclusion == 'failure' &&
      !startsWith(github.event.workflow_run.head_branch, 'claude-')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.workflow_run.head_branch }}

      - uses: anthropics/claude-code-action@v1
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          claude_args: >
            --allowedTools "Edit,Write,Read,Bash(git *),Bash(gh *),Bash(npm *),Bash(npx *)"
            --max-turns 15
          prompt: |
            CIが失敗しました。失敗ログを確認して原因を特定し、
            修正してコミット・プッシュしてください。
            修正後にPRへ修正内容のコメントを投稿してください。
```

---

## 注意点

- `id-token: write` を permissions に必ず追加する（OIDCトークン取得に必要）
- `CLAUDE_CODE_OAUTH_TOKEN` は `env:` と `with: claude_code_oauth_token:` の両方に渡す
- `--max-turns` は必ず設定する（上限なしだとサブスクの消費が激しい）
- `github.actor != 'claude[bot]'` でClaudeのpushによる再トリガーを防止
- ワークフローを変更したら必ず main にマージしてから PR を作る
- OAuthトークンは1年で期限切れになるので更新を忘れずに（`claude setup-token` で再生成）
