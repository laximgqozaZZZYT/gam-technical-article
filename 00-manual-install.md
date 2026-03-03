# GAM7 セットアップガイド（実践版）

実際のセットアップ経験に基づく、動作確認済みの手順書です。

## 前提条件

- Linux x86_64 (Ubuntu 24.04 で検証済み)
- curl がインストール済み
- Google Workspace の**管理者アカウント**
- ブラウザにアクセスできる環境（OAuth 認証で必要）

## セットアップ概要

```
Step 1: 公式インストーラで GAM バイナリをインストール
Step 2: GCP プロジェクト作成（ブラウザ操作）
Step 3: OAuth 認証の作成（ブラウザ操作）
Step 4: 接続テスト
Step 5: .env ファイルの設定
```

> **サービスアカウントについて:**
> ユーザー・グループの管理（作成/更新/削除/一覧/エクスポート）は **OAuth2 のみで可能** です。
> サービスアカウント（ドメイン全体委任）は、ユーザーのドライブやカレンダーへの代理アクセスが
> 必要な場合のみ設定してください（[補足: サービスアカウント設定](#補足-サービスアカウント設定)参照）。

---

## Step 1: GAM バイナリのインストール

### 方法 A: 公式インストーラ（推奨）

```bash
bash <(curl -s -S -L https://raw.githubusercontent.com/taers232c/GAMADV-XTD3/master/src/gam-install.sh)
```

対話プロンプトが表示されます。以下のように応答してください:

| プロンプト | 応答 | 説明 |
|---|---|---|
| `Can you run a full browser on this machine?` | **N** | SSH 接続の場合は N |
| `Are you ready to set up a Google API project for GAM?` | **N** | 後で個別に実行する |
| その他の yes/no プロンプト | **N** | すべてスキップ可能 |

> **参考:** [Google 公式ガイド](https://knowledge.workspace.google.com/admin/users/use-a-third-party-tool-for-quick-mass-provisioning?hl=ja) でも全プロンプトを N でスキップする方法が推奨されています。

インストール完了後、alias を有効化:
```bash
alias gam="/home/ubuntu/bin/gamadv-xtd3/gam"
```

> **注意:** 公式インストーラを自動化ツール（CI/CD 等）から実行すると、
> 対話プロンプトへの応答待ちで無限ループに陥ります。
> その場合は [方法 B: 手動インストール](#方法-b-手動インストール) を使用してください。

### 方法 B: 手動インストール

公式インストーラが使えない場合:

```bash
# glibc バージョン確認
ldd --version 2>&1 | head -1

# ダウンロード（glibc バージョンに合わせて URL を変更）
mkdir -p ~/bin/gamadv-xtd3
curl -L -o /tmp/gam.tar.xz \
  https://github.com/taers232c/GAMADV-XTD3/releases/download/v7.05.08/gamadv-xtd3-7.05.08-linux-x86_64-glibc2.39.tar.xz

# 展開
tar -xJf /tmp/gam.tar.xz -C ~/bin/gamadv-xtd3 --strip-components=1

# 実行確認
~/bin/gamadv-xtd3/gam version
```

#### glibc バージョンと対応バイナリ

| glibc バージョン | URL の末尾 |
|---|---|
| 2.27〜2.30 | `glibc2.27.tar.xz` |
| 2.31〜2.34 | `glibc2.31.tar.xz` |
| 2.35〜2.38 | `glibc2.35.tar.xz` |
| 2.39〜 | `glibc2.39.tar.xz` |
| 不明/古い環境 | `legacy.tar.xz` |

最新リリース: https://github.com/taers232c/GAMADV-XTD3/releases/latest

---

## Step 2: GCP プロジェクト作成

```bash
gam create project
```

1. URL が表示される → ブラウザで開く
2. **管理者アカウント**でログイン
3. GCP プロジェクトの作成を承認
4. API の有効化が自動で行われる
5. ターミナルに戻って Enter を押す

### `disableServiceAccountKeyUpload` エラーが出た場合

```
Constraint `constraints/iam.disableServiceAccountKeyUpload` violated
```

**このエラーは無視して進めて構いません。** サービスアカウントキーのアップロードが
組織ポリシーで禁止されていますが、OAuth2 のみの運用であれば問題ありません。

GCP プロジェクト自体は作成されており、次の Step 3 (OAuth 認証) に進めます。

> **ポリシー解除を試みる場合（オプション）:**
>
> 1. https://console.cloud.google.com/ でプロジェクトを選択
> 2. **IAM と管理** → **組織のポリシー**
> 3. `iam.disableServiceAccountKeyUpload` と `iam.managed.disableServiceAccountKeyUpload` の両方を検索
> 4. 各ポリシーを「親のポリシーをオーバーライド」→「適用しない(Off)」
>
> ただし、**組織ポリシー管理者ロール**が必要です。
> Workspace 管理者と GCP 組織管理者は別の権限体系のため、変更できない場合があります。
> その場合は OAuth2 のみの運用に切り替えてください。

---

## Step 3: OAuth 認証の作成

```bash
gam oauth create
```

1. スコープ選択メニューが表示される → **全選択を推奨**
2. URL が表示される → ブラウザで開く
3. **管理者アカウント**でログイン・アクセスを許可
4. SSH 環境の場合: ブラウザに「接続できません」と表示される
   → そのページの **URL をコピー** してターミナルに貼り付け

```
The authentication flow has completed.
Client OAuth2 File: /home/ubuntu/.gam/oauth2.txt, Created
```

と表示されれば成功です。

### 「このアプリはブロックされています」と表示された場合

GAMADV-XTD3 を Workspace の信頼済みアプリとして登録する必要があります:

1. https://admin.google.com/ac/owl/list?tab=configuredApps を開く
2. 「**新しいアプリを設定**」→「**OAuth アプリ名またはクライアントID で検索**」
3. クライアント ID を入力:
   ```
   838745927784-9fjaerjv5jgmfgl23cn7unbbs5q74omn.apps.googleusercontent.com
   ```
4. GAMADV-XTD3 を選択 → スコープはデフォルト →「続行」
5. 「**信頼済み**」を選択 →「続行」→「完了」

登録後、`gam oauth create` を再実行してください。

---

## Step 4: 接続テスト

```bash
# ドメイン情報の確認
gam info domain

# ユーザー一覧の取得
gam print users
```

ドメイン情報やユーザーが表示されればセットアップ完了です。

### 検証済みの出力例

```
Customer ID: C02c089rf
Primary Domain: ton-toro-curry.org
Primary Domain Verified: True
Customer Creation Time: 2026-02-20T13:13:46Z
Default Language: ja
```

---

## Step 5: .env ファイルの設定

プロジェクトルートに `.env` ファイルを作成:

```bash
cd ~/ton-toro-curry
cp .env.example .env
```

以下の値を設定:

```bash
GAM_PATH="$HOME/bin/gamadv-xtd3/gam"
DOMAIN="ton-toro-curry.org"
ADMIN_EMAIL="pigman001@ton-toro-curry.org"
DEFAULT_OU="/"
EXPORT_DIR="exports"
```

設定後、ツールキットの動作確認:

```bash
make user-list
```

---

## 補足: サービスアカウント設定

サービスアカウント（ドメイン全体委任）は以下の場合に必要です:
- ユーザーのドライブファイルへの代理アクセス
- ユーザーのカレンダーへの代理アクセス
- ユーザーのメールへの代理アクセス

**ユーザー・グループの管理操作（CRUD、一覧、エクスポート）には不要です。**

設定するには `disableServiceAccountKeyUpload` の組織ポリシー解除が必須となりますが、
GCP 組織ポリシー管理者の権限がない場合は変更できません。

### OAuth2 のみで利用可能な操作一覧

| 操作 | 対応状況 |
|---|---|
| ユーザー作成/更新/削除 | OK |
| ユーザー一覧/検索 | OK |
| グループ作成/更新/削除 | OK |
| グループメンバー管理 | OK |
| CSV エクスポート | OK |
| ドメイン情報表示 | OK |
| ユーザーのドライブ代理操作 | **要サービスアカウント** |
| ユーザーのカレンダー代理操作 | **要サービスアカウント** |
| ユーザーのメール代理操作 | **要サービスアカウント** |

---

## トラブルシューティング

### 公式インストーラが応答待ちでループする

```
Please answer yes or no.
Please answer yes or no.
...（無限ループ）
```

**原因:** 非対話環境（パイプ経由、自動化ツール等）では stdin に入力が渡らない。
**対処:** [方法 B: 手動インストール](#方法-b-手動インストール) でバイナリを直接展開する。

### `disableServiceAccountKeyUpload` エラー

```
Constraint `constraints/iam.disableServiceAccountKeyUpload` violated
```

**原因:** GCP 組織ポリシーでサービスアカウントキーのアップロードが禁止されている。
**対処:** OAuth2 のみの運用であれば**このエラーは無視可能**。Step 3 に進んでください。
ポリシー変更には「組織ポリシー管理者」ロールが必要で、Workspace 管理者権限だけでは変更できません。

### GAMADV-XTD3 が「ブロックされたアプリ」になる

**原因:** Workspace の信頼済みアプリリストに登録されていない。
**対処:** [Step 3 の手順](#このアプリはブロックされていますと表示された場合) でクライアント ID を登録する。

### `gam version` が動かない

```bash
# 実行権限の確認
chmod +x ~/bin/gamadv-xtd3/gam

# glibc バージョン不一致の確認
ldd --version 2>&1 | head -1
```

### GCP プロジェクト作成でブラウザが開かない

SSH 環境では自動でブラウザが開きません。ターミナルに表示された URL をコピーして、
手元のマシンのブラウザに貼り付けてください。

### OAuth 認証後「接続できません」エラー（SSH 環境）

これは正常な動作です。ブラウザに表示されている URL（`http://127.0.0.1:...` で始まる）を
**そのままコピー** してターミナルに貼り付けてください。`&scope=` までの部分が必要です。
