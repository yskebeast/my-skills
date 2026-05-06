---
name: claude-pr-review
description: >
  GitHub PRにClaudeが自動レビューコメントを投稿し、指摘を自動修正するスキル。
  /autofix-pr または @claude メンションで指摘を自動修正・pushまで行う。
  「PRレビューをやって」「レビュー指摘を修正して」「autofix-prを使いたい」
  「@claudeでレビューを修正したい」と言われたら必ずこのスキルを使うこと。
---

# Claude PR レビュー & 自動修正

## 前提

GitHub Actions の `claude-pr-review.yml` と `claude-assist.yml` が設置済みであること。
→ 未設置の場合は `github-actions-claude` スキルを先に実行する。

---

## レビューの流れ

```
PR作成
  ↓
claude-pr-review.yml が自動起動
  ↓
Claudeがレビューコメントを投稿（セキュリティ・バグ・N+1・バリデーション）
  ↓
自動修正（方法AまたはB）
  ↓
最終確認してマージ ← 人間は1回だけ
```

---

## 自動修正の方法

### 方法A：@claude メンション（GitHub上で完結）

PRのコメント欄に書くだけ：

```
@claude このレビュー指摘を全部修正して
```

`claude-assist.yml` が起動して自動修正 → push まで行う。

### 方法B：/autofix-pr（ローカルで常時監視）

```bash
# PRのブランチにいる状態で実行
claude
> /autofix-pr
```

動作：
- レビューコメントが来る → 自動検知 → 自動修正 → push → 待機（ループ）
- CIが失敗する → 自動修正 → push

---

## 完全自動ループ

```
takt run --auto-pr → PR作成
  ↓
claude-pr-review.yml がレビューコメントを自動投稿   ← 自動
  ↓
@claude で修正依頼 or /autofix-pr が自動検知       ← 自動
  ↓
自動修正 → push                                    ← 自動
  ↓
CI再実行 → 失敗なら claude-ci-fix.yml が自動修正   ← 自動
  ↓
最終確認してマージ                                  ← 人間1回
```

---

## レビュー観点のカスタマイズ

`claude-pr-review.yml` の `prompt:` を編集する：

```yaml
prompt: |
  レビュー観点：
  - セキュリティ（認証漏れ・SQLインジェクション・XSS）
  - バグ・ロジックエラー
  - N+1クエリ・パフォーマンス
  - 入力バリデーション不足
  - 型安全性（TypeScript any使用など）
  問題がない場合も「問題なし」のコメントを投稿すること。
```
