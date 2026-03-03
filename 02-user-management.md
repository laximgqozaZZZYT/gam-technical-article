# ユーザー管理

GAM7 ツールキットによる Google Workspace ユーザー管理の操作ガイドです。

---

## 目次

1. [ユーザー作成](#ユーザー作成)
2. [ユーザー一覧](#ユーザー一覧)
3. [ユーザー更新](#ユーザー更新)
4. [ユーザー削除](#ユーザー削除)
5. [一括作成（JSON）](#一括作成json)
6. [一括更新（JSON）](#一括更新json)
7. [一括削除（JSON）](#一括削除json)
8. [JSON エクスポート](#json-エクスポート)
9. [GAM コマンドリファレンス](#gam-コマンドリファレンス)
10. [よくあるエラーと対処法](#よくあるエラーと対処法)

---

## ユーザー作成

対話式で Google Workspace ユーザーを1件作成します。

```bash
npm run user:create
```

### 入力項目

| 項目 | 説明 | 例 |
|------|------|------|
| メールアドレス | ユーザーのメールアドレス | `user@example.com` |
| 名 (First Name) | ユーザーの名前 | `Taro` |
| 姓 (Last Name) | ユーザーの苗字 | `Yamada` |
| パスワード | 初期パスワード（空欄で自動生成） | `MyP@ss123!` |
| 組織部門 (OU) | 所属する組織部門 | `/Sales` |

### 動作

1. 各項目を対話式で入力
2. パスワードを空欄にすると安全なランダムパスワードが自動生成されます
3. 入力内容の確認画面が表示されます
4. 確認後、ユーザーが作成されます
5. 自動生成パスワードの場合、作成後にパスワードが表示されます

---

## ユーザー一覧

```bash
npm run user:list
```

- 検索キーワードを入力すると、名前またはメールアドレスに一致するユーザーを検索します
- 空欄の場合は全ユーザーを表示します

---

## ユーザー更新

メニュー形式でユーザー情報を更新します。

```bash
npm run user:update
```

### メニュー項目

| 項目 | 説明 |
|------|------|
| 名前変更 | 名 (First Name) と姓 (Last Name) を変更 |
| パスワード変更 | パスワードを変更（空欄で自動生成） |
| 組織部門変更 | 所属する組織部門 (OU) を変更 |
| 停止/有効化 | アカウントの停止または有効化 |
| 管理者権限 | 管理者権限の付与または削除 |
| 終了 | 更新メニューを終了 |

---

## ユーザー削除

二重確認付きでユーザーを削除します。

```bash
npm run user:delete
```

### 削除の流れ

1. 削除対象のメールアドレスを入力
2. ユーザーの現在の情報が表示されます
3. **一次確認**: 「本当に削除しますか?」の確認
4. **二次確認**: メールアドレスの再入力による確認
5. 両方の確認を通過した場合のみ削除が実行されます

---

## 一括作成（JSON）

JSON ファイルから複数ユーザーを一括で作成します。

```bash
npm run user:bulk-create -- --file templates/users-create.json
```

### JSON フォーマット

テンプレートファイル: `templates/users-create.json`

```json
[
  {
    "email": "user@example.com",
    "firstname": "太郎",
    "lastname": "山田",
    "password": "Pass123!",
    "orgunit": "/"
  }
]
```

| フィールド | 必須 | 説明 |
|-----------|------|------|
| `email` | はい | メールアドレス |
| `firstname` | はい | 名 |
| `lastname` | はい | 姓 |
| `password` | いいえ | パスワード（省略で自動生成） |
| `orgunit` | いいえ | 組織部門（省略でデフォルト OU） |

---

## 一括更新（JSON）

JSON ファイルから複数ユーザーを一括更新します。空欄のフィールドはスキップされます。

```bash
npm run user:bulk-update -- --file templates/users-update.json
```

### JSON フォーマット

テンプレートファイル: `templates/users-update.json`

```json
[
  {
    "email": "user@example.com",
    "firstname": "",
    "lastname": "",
    "password": "",
    "orgunit": "",
    "suspended": false
  }
]
```

> 変更したいフィールドのみ値を設定してください。空文字列のフィールドはスキップされます。

---

## 一括削除（JSON）

JSON ファイルから複数ユーザーを一括削除します（件数確認 + 二重確認あり）。

```bash
npm run user:bulk-delete -- --file templates/users-delete.json
```

### JSON フォーマット

テンプレートファイル: `templates/users-delete.json`

```json
[
  { "email": "user@example.com" }
]
```

### 削除確認の流れ

1. 削除対象の一覧が赤色で表示されます
2. **一次確認**: 「本当に削除しますか?」の確認
3. **二次確認**: 削除件数を再入力による確認
4. 両方の確認を通過した場合のみ削除が実行されます

---

## JSON エクスポート

現在のユーザー情報を JSON 形式でエクスポートします。エクスポートした JSON は一括更新や一括削除の入力ファイルとして利用できます。

```bash
npm run export:users-json
```

### 出力先

```
exports/users-YYYYMMDD-HHMMSS.json
```

### 出力フィールド

| フィールド | 説明 |
|-----------|------|
| `email` | メインのメールアドレス |
| `firstname` | 名 |
| `lastname` | 姓 |
| `orgunit` | 組織部門（OU） |
| `suspended` | 停止状態 |
| `isAdmin` | 管理者かどうか |
| `lastLoginTime` | 最終ログイン日時 |
| `creationTime` | アカウント作成日時 |

### エクスポート → 編集 → インポートの流れ

```bash
# 1. エクスポート
npm run export:users-json

# 2. JSON を編集（例: 組織部門を一括変更）
# exports/users-*.json を編集

# 3. 編集した JSON で一括更新
npm run user:bulk-update -- --file exports/users-*.json
```

---

## GAM コマンドリファレンス

ツールキット内部で使用している主要な GAM コマンドの一覧です。

```bash
# ユーザー作成
gam create user EMAIL firstname FIRST lastname LAST password PASS org OU

# ユーザー一覧
gam print users allfields

# ユーザー情報取得
gam info user EMAIL

# ユーザー更新
gam update user EMAIL firstname FIRST lastname LAST
gam update user EMAIL password NEWPASS
gam update user EMAIL org NEWOU
gam update user EMAIL suspended on/off
gam update user EMAIL admin on/off

# ユーザー削除
gam delete user EMAIL
```

---

## よくあるエラーと対処法

### Entity Already Exists

同じメールアドレスのユーザーが既に存在しています。`npm run user:list` で確認し、`npm run user:update` で更新してください。

### Entity Does Not Exist

指定したメールアドレスのユーザーが見つかりません。メールアドレスを確認してください。

### Invalid Org Unit

指定した組織部門 (OU) が存在しません。OU のパスは `/` で始まる必要があります（例: `/Sales`）。

### Insufficient Permission

GAM のサービスアカウントに必要な権限がありません。`npm run setup` を再実行してスコープを更新してください。
