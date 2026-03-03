# グループ管理

Google Workspace のグループを GAM7 ツールキットで管理するためのガイドです。

---

## 目次

- [グループ作成](#グループ作成)
- [グループ一覧](#グループ一覧)
- [メンバー管理](#メンバー管理)
- [グループ設定更新](#グループ設定更新)
- [グループ削除](#グループ削除)
- [一括作成（JSON）](#一括作成json)
- [一括更新（JSON）](#一括更新json)
- [一括削除（JSON）](#一括削除json)
- [JSON エクスポート](#json-エクスポート)
- [グループ設定リファレンス](#グループ設定リファレンス)
- [よくあるエラーと対処法](#よくあるエラーと対処法)

---

## グループ作成

```bash
npm run group:create
```

### 入力項目

| 項目 | 説明 | 例 |
|------|------|-----|
| メールアドレス | グループのメールアドレス | `team-dev@example.com` |
| グループ名 | 表示名 | `開発チーム` |
| 説明 | グループの説明文 | `開発チームのメーリングリスト` |
| 投稿権限 | 誰が投稿できるか | メンバーのみ投稿可能 |

---

## グループ一覧

```bash
npm run group:list
```

キーワードを入力するとグループ名・メールアドレスで検索できます。空欄で全件表示。

---

## メンバー管理

```bash
npm run group:members
```

### 操作メニュー

| 操作 | 説明 |
|------|------|
| メンバー追加 | ユーザーをグループに追加（ロール選択あり） |
| メンバー削除 | ユーザーをグループから削除 |
| ロール変更 | MEMBER / MANAGER / OWNER を変更 |
| メンバー一覧 | 現在のメンバーを表示 |
| 終了 | メンバー管理を終了 |

### ロールの種類

| ロール | 説明 |
|--------|------|
| MEMBER | 一般メンバー |
| MANAGER | 管理者。メンバーの追加・削除が可能 |
| OWNER | オーナー。グループ設定の変更が可能 |

---

## グループ設定更新

```bash
npm run group:update
```

メニュー形式でグループ名・説明・投稿権限・参加権限を変更できます。

---

## グループ削除

```bash
npm run group:delete
```

二重確認（確認 + メールアドレス再入力）が必要です。

---

## 一括作成（JSON）

```bash
npm run group:bulk-create -- --file templates/groups-create.json
```

### JSON フォーマット（全設定対応）

```json
[
  {
    "email": "team@example.com",
    "name": "チーム名",
    "description": "説明",
    "whocanpostmessage": "ALL_MEMBERS_CAN_POST",
    "whocanjoin": "INVITED_CAN_JOIN",
    "whocanviewgroup": "ALL_IN_DOMAIN_CAN_VIEW",
    "allowexternalmembers": false,
    "enablecollaborativeinbox": true,
    "includeinglobaladdresslist": true
  }
]
```

> `email` と `name` は必須です。他のフィールドは省略するとデフォルト値が適用されます。

---

## 一括更新（JSON）

```bash
npm run group:bulk-update -- --file templates/groups-update.json
```

### JSON フォーマット

```json
[
  {
    "email": "team@example.com",
    "name": "",
    "description": "",
    "settings": {
      "whocanpostmessage": "",
      "whocanjoin": "",
      "allowexternalmembers": false
    }
  }
]
```

> 空文字列のフィールドはスキップされます。変更したい項目のみ値を設定してください。

---

## 一括削除（JSON）

```bash
npm run group:bulk-delete -- --file templates/groups-delete.json
```

### JSON フォーマット

```json
[
  { "email": "team@example.com" }
]
```

削除前に対象一覧の表示 + 件数確認の二重チェックが行われます。

---

## JSON エクスポート

現在のグループ情報を JSON 形式でエクスポートします。

```bash
npm run export:groups-json
```

### 出力先

```
exports/groups-YYYYMMDD-HHMMSS.json
```

### 出力内容

グループの基本情報（email, name, description）に加え、以下の設定が含まれます:

- 投稿権限（whoCanPostMessage 等）
- 参加権限（whoCanJoin, allowExternalMembers 等）
- 閲覧権限（whoCanViewGroup 等）
- 承認設定（messageModerationLevel 等）
- コラボ設定（enableCollaborativeInbox 等）

### エクスポート → 編集 → インポートの流れ

```bash
# 1. エクスポート
npm run export:groups-json

# 2. JSON を編集
# exports/groups-*.json を編集

# 3. 編集した JSON で一括更新
npm run group:bulk-update -- --file exports/groups-*.json
```

---

## グループ設定リファレンス

JSON 一括作成・更新で使用可能な全設定フィールド:

### 投稿

| フィールド | 説明 | 主な値 |
|-----------|------|--------|
| `whocanpostmessage` | 投稿権限 | `ANYONE_CAN_POST`, `ALL_IN_DOMAIN_CAN_POST`, `ALL_MEMBERS_CAN_POST`, `ALL_MANAGERS_CAN_POST`, `ALL_OWNERS_CAN_POST` |
| `allowwebposting` | Web 投稿の許可 | `true` / `false` |
| `memberscanpostasthegroup` | グループ名での投稿 | `true` / `false` |

### 参加

| フィールド | 説明 | 主な値 |
|-----------|------|--------|
| `whocanjoin` | 参加権限 | `ANYONE_CAN_JOIN`, `ALL_IN_DOMAIN_CAN_JOIN`, `INVITED_CAN_JOIN`, `CAN_REQUEST_TO_JOIN` |
| `allowexternalmembers` | 外部メンバー許可 | `true` / `false` |
| `whocanleavegroup` | 退出権限 | `ALL_MEMBERS_CAN_LEAVE`, `ALL_MANAGERS_CAN_LEAVE`, `NONE_CAN_LEAVE` |

### 閲覧

| フィールド | 説明 | 主な値 |
|-----------|------|--------|
| `whocanviewgroup` | グループ表示権限 | `ANYONE_CAN_VIEW`, `ALL_IN_DOMAIN_CAN_VIEW`, `ALL_MEMBERS_CAN_VIEW`, `ALL_MANAGERS_CAN_VIEW` |
| `whocanviewmembership` | メンバー表示権限 | 同上 |

### その他

| フィールド | 説明 |
|-----------|------|
| `enablecollaborativeinbox` | コラボ受信トレイの有効化 |
| `includeinglobaladdresslist` | グローバルアドレスリストへの掲載 |
| `messagemoderationlevel` | メッセージの承認レベル |
| `replyto` | 返信先設定 |
| `archiveonly` | アーカイブ専用 |

---

## よくあるエラーと対処法

### Entity Already Exists

同じメールアドレスのグループが既に存在しています。`npm run group:list` で確認し、`npm run group:update` で設定を変更してください。

### Entity Does Not Exist

指定したメールアドレスのグループが存在しません。メールアドレスを確認してください。

### Insufficient Permission

サービスアカウントに必要な権限がありません。`npm run setup` を再実行してスコープを更新してください。
