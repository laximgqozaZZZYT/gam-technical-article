# エクスポートガイド

## 概要

GAM7 ツールキットのエクスポート機能を使用して、Google Workspace のユーザー・グループ情報を CSV または JSON ファイルとして出力できます。

エクスポートされたファイルは `exports/` ディレクトリに保存され、ファイル名にはタイムスタンプが付与されます。

### コマンド一覧

| コマンド | 説明 |
|---|---|
| `npm run export:users` | ユーザー一覧を CSV エクスポート |
| `npm run export:users-json` | ユーザー一覧を JSON エクスポート |
| `npm run export:groups` | グループ一覧を CSV エクスポート |
| `npm run export:groups-json` | グループ一覧を JSON エクスポート |
| `npm run export:all` | 全データを CSV 一括エクスポート |
| `npm run export:all-json` | 全データを JSON 一括エクスポート |

---

## JSON エクスポート

### ユーザー

```bash
npm run export:users-json
```

出力先: `exports/users-YYYYMMDD-HHMMSS.json`

出力されるフィールド:

| フィールド | 説明 |
|-----------|------|
| `email` | メインのメールアドレス |
| `firstname` | 名 |
| `lastname` | 姓 |
| `orgunit` | 組織部門（OU） |
| `suspended` | 停止状態（true/false） |
| `isAdmin` | 管理者（true/false） |
| `lastLoginTime` | 最終ログイン日時 |
| `creationTime` | アカウント作成日時 |

### グループ

```bash
npm run export:groups-json
```

出力先: `exports/groups-YYYYMMDD-HHMMSS.json`

グループの基本情報（email, name, description）に加え、投稿権限・参加権限・閲覧権限・コラボ設定など全設定が含まれます。

---

## CSV エクスポート

### ユーザー

```bash
npm run export:users
```

出力先: `exports/users-YYYYMMDD-HHMMSS.csv`

`allfields` オプションにより、Google Workspace で利用可能な全フィールドが出力されます。

### グループ

```bash
npm run export:groups
```

出力先: `exports/groups-YYYYMMDD-HHMMSS.csv`

### 全データ一括

```bash
npm run export:all
```

タイムスタンプ付きのサブディレクトリに3ファイルを出力:

```
exports/export-YYYYMMDD-HHMMSS/
  ├── users.csv
  ├── groups.csv
  └── group-members.csv
```

---

## エクスポート → 編集 → インポートの流れ

JSON エクスポートを使えば、現在の Google Workspace の状態をダウンロードし、編集して一括更新できます。

```bash
# 1. 現在のユーザー情報をエクスポート
npm run export:users-json

# 2. JSON を編集（例: 特定ユーザーの組織部門を変更）
# exports/users-20260221-143000.json を編集

# 3. 編集した JSON で一括更新
npm run user:bulk-update -- --file exports/users-20260221-143000.json
```

グループも同様:

```bash
npm run export:groups-json
# JSON を編集
npm run group:bulk-update -- --file exports/groups-20260221-143000.json
```

---

## バックアップ運用

### 手動バックアップ（月次）

```bash
# 全データを JSON でエクスポート
npm run export:all-json
```

### cron による自動バックアップ

```bash
# crontab -e で以下を追加（毎日深夜3時に実行）
0 3 * * * cd /path/to/project && npm run export:all-json >> /var/log/gam-export.log 2>&1
```

### バックアップの世代管理

```bash
# 30日以上前のエクスポートを削除
find exports/ -type f -name "*.json" -mtime +30 -delete
find exports/ -type d -name "export-*" -mtime +30 -exec rm -rf {} +
```

---

## カスタムエクスポート

GAM を直接使用して特定のフィールドのみを出力できます。

```bash
# 停止中ユーザーのみ
gam redirect csv exports/suspended-users.csv print users query "isSuspended=true" primaryemail name suspended

# 管理者のみ
gam redirect csv exports/admins.csv print users query "isAdmin=true" primaryemail name isadmin

# 特定グループのメンバーのみ
gam redirect csv exports/team-members.csv print group-members group team@example.com
```

> カスタムエクスポートの詳細は [GAM7 Wiki](https://github.com/taers232c/GAMADV-XTD3/wiki) を参照してください。
