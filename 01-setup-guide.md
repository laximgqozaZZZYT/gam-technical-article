# GAM7 セットアップガイド

> **実践版ガイドを参照してください:**
> 実際の導入経験に基づく動作確認済みの手順書は [00-manual-install.md](./00-manual-install.md) にあります。
> 本ドキュメントは補足的なリファレンスです。

## セットアップの流れ

```
1. GAM バイナリのインストール（公式インストーラ or 手動）
2. GCP プロジェクトの作成
3. OAuth 認証の作成
4. 接続テスト
5. .env ファイルの設定
```

詳細は [実践版セットアップガイド](./00-manual-install.md) を参照してください。

---

## 認証方式について

### OAuth2 のみ（推奨・検証済み）

ユーザー・グループの管理操作（作成/更新/削除/一覧/エクスポート）は OAuth2 のみで可能です。
`gam create project` → `gam oauth create` で完了します。

`disableServiceAccountKeyUpload` エラーが出ても、OAuth2 のみの運用であれば無視して進められます。

### サービスアカウント（ドメイン全体委任）

ユーザーのドライブ・カレンダー・メールへの**代理アクセス**が必要な場合のみ必要です。
設定には以下が必要:
- GCP 組織ポリシー `iam.disableServiceAccountKeyUpload` の解除
- Google Admin Console でのドメイン全体の委任設定

> 組織ポリシーの変更には「組織ポリシー管理者」ロールが必要です。
> Workspace 管理者権限だけでは変更できない場合があります。

---

## OAuth スコープリファレンス

### 管理操作に必要なスコープ（最低限）

| スコープ | 用途 |
|---|---|
| `admin.directory.user` | ユーザー管理 |
| `admin.directory.group` | グループ管理 |
| `admin.directory.orgunit` | 組織部門管理 |
| `admin.directory.domain` | ドメイン情報 |
| `admin.directory.customer` | 顧客情報 |

### 全スコープ選択（推奨）

初回セットアップでは `gam oauth create` で全スコープを選択することを推奨します。
必要に応じて後から `gam oauth create` を再実行してスコープを制限できます。

---

## .env ファイルの設定

```bash
cp .env.example .env
```

```bash
# GAM 実行ファイルのパス
GAM_PATH="$HOME/bin/gamadv-xtd3/gam"

# Google Workspace ドメイン
DOMAIN="ton-toro-curry.org"

# 管理者メールアドレス
ADMIN_EMAIL="pigman001@ton-toro-curry.org"

# デフォルト組織部門
DEFAULT_OU="/"

# エクスポートディレクトリ
EXPORT_DIR="exports"
```

---

## トラブルシューティング

詳細は [実践版セットアップガイドのトラブルシューティング](./00-manual-install.md#トラブルシューティング) を参照してください。

### よくある問題（早見表）

| 症状 | 原因 | 対処 |
|---|---|---|
| インストーラが `yes or no` で無限ループ | 非対話環境で実行 | 手動インストール or ターミナルで直接実行 |
| `disableServiceAccountKeyUpload` エラー | GCP 組織ポリシー | OAuth2 のみなら無視可。解除には組織ポリシー管理者が必要 |
| 「このアプリはブロックされています」 | 信頼済みアプリ未登録 | 管理コンソールでクライアントID登録 |
| `Token has been expired` | OAuth トークン期限切れ | `gam oauth create` を再実行 |
| `Insufficient Permission` | スコープ不足 or 委任未設定 | `gam oauth create` でスコープ追加 |

---

## 参考リンク

- [GAMADV-XTD3 GitHub](https://github.com/taers232c/GAMADV-XTD3)
- [GAMADV-XTD3 Wiki](https://github.com/taers232c/GAMADV-XTD3/wiki)
- [Google Workspace 一括プロビジョニングガイド](https://knowledge.workspace.google.com/admin/users/use-a-third-party-tool-for-quick-mass-provisioning?hl=ja)
- [Google Admin Console](https://admin.google.com/)
- [Google Cloud Console](https://console.cloud.google.com/)
