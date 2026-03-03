# GAMADV-XTD3 (GAM7) 運用ガイド

Google Workspace をコマンドラインで管理するための GAMADV-XTD3（以下 GAM）の導入から運用までを網羅したガイドです。

> **対象バージョン:** GAM 7.x（GAMADV-XTD3）
> **公式リポジトリ:** https://github.com/taers232c/GAMADV-XTD3
> **公式 Wiki:** https://github.com/taers232c/GAMADV-XTD3/wiki

---

## 目次

1. [概要](#1-概要)
2. [前提条件](#2-前提条件)
3. [インストール](#3-インストール)
4. [初期設定](#4-初期設定)
5. [ユーザー管理](#5-ユーザー管理)
6. [グループ管理](#6-グループ管理)
7. [グループメンバー管理](#7-グループメンバー管理)
8. [エクスポート](#8-エクスポート)
9. [CSV 一括処理の基本](#9-csv-一括処理の基本)
10. [サンプル CSV ファイル一覧](#10-サンプル-csv-ファイル一覧)
11. [運用パターン](#11-運用パターン)
12. [トラブルシューティング](#12-トラブルシューティング)
13. [属性リファレンス](#13-属性リファレンス)
14. [公式リファレンスリンク](#14-公式リファレンスリンク)

---

## 1. 概要

GAM（GAMADV-XTD3 / GAM7）は、Google Workspace の管理操作をコマンドラインから実行できる無料のオープンソースツールです。Ross Scroggs 氏が Jay Lee 氏のオリジナル GAM を拡張して開発・保守しています。

### GAM でできること

- ユーザーの作成・更新・削除・停止/復帰
- グループの作成・更新・削除・設定変更
- グループメンバーの追加・削除・ロール変更・同期
- 組織部門 (OU) の管理
- CSV を使った一括操作（数百〜数千件を並行処理）
- ユーザー/グループ情報のエクスポート
- ドライブ、カレンダー、Gmail 等の管理（本ガイドでは対象外）

### Web UI との比較

| 操作 | Web UI (Admin Console) | GAM |
|------|----------------------|-----|
| ユーザー 1 件作成 | 手作業 | `gam create user ...` |
| ユーザー 100 件作成 | CSV アップロード（項目制限あり） | `gam csv ... gam create user ...`（全属性対応） |
| グループ設定変更 | 画面で 1 グループずつ | `gam csv ... gam update group ...`（一括） |
| メンバー一括追加 | 画面から CSV アップロード | `gam csv ... gam update group ... add ...` |
| 情報エクスポート | 画面から限定項目 | `gam print users/groups allfields`（全項目） |

---

## 2. 前提条件

### 必須要件

| 要件 | 説明 |
|------|------|
| **Google Workspace エディション** | 有料版、Education、または Non-profit。**無料版 (Legacy Free) は非対応** |
| **GCP API プロジェクト** | Google API の利用許可と使用量追跡のために必要 |
| **管理者アカウント** | スーパー管理者または委任管理者の権限 |
| **サービスアカウント** | ユーザーのドライブ・カレンダー・Gmail 等にアクセスする場合に必要 |

---

## 3. インストール

### 3-1. Linux / macOS / Cloud Shell

#### 自動インストール（推奨）

```bash
# デフォルトパス $HOME/bin/gamadv-xtd3/ にインストール
bash <(curl -s -S -L https://raw.githubusercontent.com/taers232c/GAMADV-XTD3/master/src/gam-install.sh)

# カスタムパスを指定
bash <(curl -s -S -L https://raw.githubusercontent.com/taers232c/GAMADV-XTD3/master/src/gam-install.sh) -d /opt/gam

# 最新版にアップデート
bash <(curl -s -S -L https://raw.githubusercontent.com/taers232c/GAMADV-XTD3/master/src/gam-install.sh) -l
```

#### 手動インストール（Linux）

1. [Releases ページ](https://github.com/taers232c/GAMADV-XTD3/releases) から OS・アーキテクチャに合ったアーカイブをダウンロード
2. 展開して PATH を通す

```bash
tar -xf gamadv-xtd3-7.x.y-linux-x86_64-glibc2.35.tar.xz
mv gamadv-xtd3 ~/bin/
export PATH="$HOME/bin/gamadv-xtd3:$PATH"
```

#### 手動インストール（macOS）

```bash
# Apple Silicon (M1/M2/M3/M4)
tar -xf gamadv-xtd3-7.x.y-macos-arm64.tar.xz

# Intel
tar -xf gamadv-xtd3-7.x.y-macos-x86_64.tar.xz

mv gamadv-xtd3 ~/bin/
export PATH="$HOME/bin/gamadv-xtd3:$PATH"
```

### 3-2. Windows

#### MSI インストーラ（推奨）

`gamadv-xtd3-7.x.y-windows-x86_64.msi` をダウンロードし、ウィザードに従ってインストール。PATH は自動設定されます。

#### Winget

```powershell
winget install taers232c.GAMADV-XTD3 --location C:\GAMADV-XTD3
```

#### ZIP 版

1. `gamadv-xtd3-7.x.y-windows-x86_64.zip` を展開
2. 展開先フォルダを PATH に追加

### 3-3. インストール確認

```bash
gam version
# GAM 7.xx.yy - https://github.com/taers232c/GAMADV-XTD3 ...
```

---

## 4. 初期設定

### 4-1. GCP プロジェクト作成

```bash
# 自動作成（推奨）
gam create project

# 既存プロジェクトを使用
gam use project
```

> **権限エラーが出る場合:** GCP の IAM で管理者に `Project Creator` と `Organization Policy Administrator` のロールを付与してください。

### 4-2. OAuth 認可

```bash
gam oauth create
```

1. 表示される URL をブラウザで開く
2. 管理者アカウントでログイン
3. 必要な API スコープを許可
4. 認可コードをターミナルに貼り付け

認可トークンは `~/.gam/oauth2.txt` に保存されます。

> **ヘッドレス環境:** 2022年2月28日以降、OOB（Out-of-Band）フローは廃止されました。GUI 環境で事前に認可し、トークンファイルをコピーしてください。

### 4-3. サービスアカウント設定（ユーザー代行操作に必要）

```bash
gam create sa
```

Admin Console で以下を設定:
1. **セキュリティ > API コントロール > ドメイン全体の委譲**
2. サービスアカウントのクライアント ID を追加
3. 必要なスコープを許可

### 4-4. gam.cfg 設定

設定ファイルは `~/.gam/gam.cfg` に配置されます。

```ini
[DEFAULT]
# 管理者メールアドレス
admin_email = admin@example.com

# Google ドメイン
domain = example.com

# カスタマー ID
customer_id = C123456789

# API 呼び出し制限（デフォルト: 1000/60秒）
api_calls_rate_limit = 1000

# バッチ処理の並列数（デフォルト: 50）
batch_size = 50

# CSV 出力の改行コード（cr / lf / crlf）
csv_output_line_terminator = lf
```

#### マルチドメイン対応

```ini
[DEFAULT]
admin_email = admin@domain1.com
domain = domain1.com

[domain2]
admin_email = admin@domain2.com
domain = domain2.com
```

```bash
# ドメイン切り替え
gam select domain2
gam select DEFAULT
```

### 4-5. 動作確認

```bash
# ドメイン情報
gam info domain

# 管理者ユーザー情報
gam info user admin@example.com

# ユーザー一覧
gam print users
```

### 4-6. ファイルパーミッション（Linux/macOS）

```bash
chmod 700 ~/.gam
chmod 600 ~/.gam/oauth2.txt
chmod 600 ~/.gam/oauth2service.json
chmod 600 ~/.gam/client_secrets.json
```

---

## 5. ユーザー管理

### 5-1. ユーザー作成

#### 単体作成

```bash
gam create user user1@example.com \
  firstname "太郎" \
  lastname "山田" \
  password "P@ssw0rd!" \
  ou "/営業部" \
  changepassword true
```

#### ランダムパスワードで作成

```bash
gam create user user1@example.com \
  firstname "太郎" \
  lastname "山田" \
  password random 16 \
  ou "/営業部" \
  changepassword true \
  notify admin@example.com
```

#### CSV 一括作成

```bash
gam csv ./csv/users-create.csv gam create user "~email" \
  firstname "~firstname" \
  lastname "~lastname" \
  password "~password" \
  ou "~orgunitpath" \
  changepassword "~changepassword"
```

**CSV: `csv/users-create.csv`**

```csv
email,firstname,lastname,password,orgunitpath,changepassword
user1@example.com,太郎,山田,P@ssw0rd!,/営業部,true
```

#### 全属性での CSV 一括作成

```bash
gam csv ./csv/users-create-full.csv gam create user "~email" \
  firstname "~firstname" \
  lastname "~lastname" \
  password "~password" \
  ou "~orgunitpath" \
  changepassword "~changepassword" \
  recoveryemail "~recoveryemail" \
  recoveryphone "~recoveryphone" \
  phone type work value "~workphone" primary \
  phone type mobile value "~mobilephone" notprimary \
  address type work streetaddress "~streetaddress" \
    locality "~locality" region "~region" \
    postalcode "~postalcode" country "~country" primary \
  organization type work name "~orgname" \
    title "~title" department "~department" \
    costcenter "~costcenter" primary \
  relation manager "~manager" \
  employeeid "~employeeid" \
  externalid organization "~externalid" \
  note text_plain "~note"
```

**CSV: `csv/users-create-full.csv`**

```csv
email,firstname,lastname,password,orgunitpath,changepassword,recoveryemail,recoveryphone,workphone,mobilephone,streetaddress,locality,region,postalcode,country,orgname,title,department,costcenter,manager,employeeid,externalid,note
user1@example.com,太郎,山田,P@ssw0rd!,/営業部,true,taro@personal.com,+819012345678,03-1234-5678,090-1234-5678,千代田区丸の内1-1-1,東京都,東京,100-0005,JP,株式会社サンプル,部長,営業部,CC-001,boss@example.com,EMP001,ORG-001,営業部の部長です
```

> **recoveryphone の注意:** E.164 形式（`+819012345678`）で指定。ハイフンは不可。Google が実在確認を行うためダミー番号も拒否されます。

### 5-2. ユーザー更新

#### 単体更新

```bash
gam update user user1@example.com \
  firstname "太郎" \
  lastname "田中" \
  ou "/企画部"
```

#### CSV 一括更新

```bash
gam csv ./csv/users-update.csv gam update user "~email" \
  firstname "~firstname" \
  lastname "~lastname" \
  ou "~orgunitpath" \
  suspended "~suspended"
```

**CSV: `csv/users-update.csv`**

```csv
email,firstname,lastname,orgunitpath,suspended
user1@example.com,太郎,田中,/企画部,false
```

> **重要:** 空のカラムがある場合、その属性は空文字に更新されます。更新不要な属性は CSV から列ごと削除してください。

#### 便利なオプション

| オプション | 説明 |
|-----------|------|
| `createifnotfound` | ユーザーが存在しない場合は新規作成 |
| `noactionifalias` | エイリアスに対しては処理をスキップ |
| `updateprimaryemail <正規表現> <置換>` | メールアドレスを正規表現で一括変更 |
| `immutableous <OUパス>` | 指定 OU のユーザーは OU 変更をスキップ |

### 5-3. ユーザー削除

#### 単体削除

```bash
gam delete user user1@example.com
```

#### CSV 一括削除

```bash
gam csv ./csv/users-delete.csv gam delete user "~email"
```

**CSV: `csv/users-delete.csv`**

```csv
email
user1@example.com
user2@example.com
```

#### 削除ユーザーの復元

```bash
# 削除から 20 日以内であれば復元可能
gam undelete user user1@example.com ou "/営業部"
```

### 5-4. ユーザー停止/復帰

```bash
# 停止
gam suspend user user1@example.com

# 復帰
gam unsuspend user user1@example.com

# CSV 一括停止
gam csv ./csv/users-suspend.csv gam suspend user "~email"

# CSV 一括復帰
gam csv ./csv/users-suspend.csv gam unsuspend user "~email"
```

**CSV: `csv/users-suspend.csv`**

```csv
email
user1@example.com
user2@example.com
```

> **WEB_LOGIN_REQUIRED に関する注意:** 新規作成直後のアカウントは、Google により `WEB_LOGIN_REQUIRED` で自動停止されることがあります。この状態は GAM の `unsuspend` では復帰できません。ユーザー自身がブラウザから初回ログインを行う必要があります。

### 5-5. パスワードリセット

```bash
# 単体（ランダムパスワード + 次回変更強制 + 管理者に通知）
gam update user user1@example.com \
  password random changepassword true \
  notify admin@example.com

# CSV 一括リセット
gam csv ./csv/users-password-reset.csv gam update user "~email" \
  password random changepassword true \
  notify "~notifyemail"
```

**CSV: `csv/users-password-reset.csv`**

```csv
email,notifyemail
user1@example.com,admin@example.com
user2@example.com,admin@example.com
```

### 5-6. OU（組織部門）一括移動

```bash
gam csv ./csv/users-move-ou.csv gam update user "~email" ou "~newou"
```

**CSV: `csv/users-move-ou.csv`**

```csv
email,newou
user1@example.com,/営業部/大阪支店
user2@example.com,/企画部
```

### 5-7. OU の作成・削除

```bash
# 作成
gam create org "/営業部"
gam create org "/営業部/大阪支店"

# 削除（OU が空であること）
gam delete org "/営業部/大阪支店"
```

---

## 6. グループ管理

### 6-1. グループ作成

#### 単体作成

```bash
gam create group sales-team@example.com \
  name "営業チーム" \
  description "営業部門の全体グループ"
```

#### accesstype ショートカットを使った作成

`accesstype` を指定すると、複数の設定が一括でプリセットされます。

```bash
gam create group team@example.com \
  name "チーム" \
  accesstype team
```

| accesstype | 説明 | 主な用途 |
|-----------|------|---------|
| `public` | 誰でも参加・閲覧可能 | 公開情報発信 |
| `team` | 組織内チーム向け | 部署グループ |
| `announcementonly` | オーナー/マネージャーのみ投稿可 | お知らせ配信 |
| `restricted` | メンバーのみ、最も厳格 | 機密プロジェクト |

#### CSV 一括作成

```bash
gam csv ./csv/groups-create.csv gam create group "~email" \
  name "~name" \
  description "~description"
```

**CSV: `csv/groups-create.csv`**

```csv
email,name,description
sales-team@example.com,営業チーム,営業部門の全体グループ
hr-team@example.com,人事チーム,人事部門の全体グループ
```

#### 全設定での CSV 一括作成

```bash
gam csv ./csv/groups-create-full.csv gam create group "~email" \
  name "~name" \
  description "~description" \
  whocanpostmessage "~whocanpostmessage" \
  whocanjoin "~whocanjoin" \
  whocanviewgroup "~whocanviewgroup" \
  whocanviewmembership "~whocanviewmembership" \
  whocancontactowner "~whocancontactowner" \
  whocandiscovergroup "~whocandiscovergroup" \
  whocanadd "~whocanadd" \
  whocanleavegroup "~whocanleavegroup" \
  allowexternalmembers "~allowexternalmembers" \
  allowwebposting "~allowwebposting" \
  memberscanpostasthegroup "~memberscanpostasthegroup" \
  defaultsender "~defaultsender" \
  messagemoderationlevel "~messagemoderationlevel" \
  spammoderationlevel "~spammoderationlevel" \
  replyto "~replyto" \
  customreplyto "~customreplyto" \
  sendmessagedenynotification "~sendmessagedenynotification" \
  defaultmessagedenynotificationtext "~defaultmessagedenynotificationtext" \
  enablecollaborativeinbox "~enablecollaborativeinbox" \
  includeinglobaladdresslist "~includeinglobaladdresslist" \
  includecustomfooter "~includecustomfooter" \
  customfootertext "~customfootertext" \
  archiveonly "~archiveonly" \
  isarchived "~isarchived"
```

> **`csv/groups-create-full.csv`** には一般チーム/お知らせ専用/共同トレイの 3 パターンのサンプルが含まれています。

#### 既存グループの設定をコピーして作成

```bash
gam create group new-team@example.com \
  copyfrom sales-team@example.com \
  name "新チーム" \
  description "新しいチーム"
```

> **`copyfrom` でコピーされない属性:** name, description, email, admincreated, aliases

### 6-2. グループ設定更新

```bash
# 単体更新
gam update group sales-team@example.com \
  whocanpostmessage all_in_domain_can_post \
  allowexternalmembers true

# CSV 一括更新
gam csv ./csv/groups-update.csv gam update group "~email" \
  name "~name" \
  description "~description" \
  whocanpostmessage "~whocanpostmessage" \
  whocanjoin "~whocanjoin" \
  whocanviewgroup "~whocanviewgroup" \
  allowexternalmembers "~allowexternalmembers" \
  enablecollaborativeinbox "~enablecollaborativeinbox" \
  includeinglobaladdresslist "~includeinglobaladdresslist"
```

#### セキュリティグループへの変換

```bash
gam update group secure@example.com makesecuritygroup
```

> **不可逆操作:** セキュリティグループに変換すると、通常の Google グループには戻せません。

### 6-3. グループ削除

```bash
# 単体
gam delete group sales-team@example.com

# CSV 一括
gam csv ./csv/groups-delete.csv gam delete group "~email"
```

**CSV: `csv/groups-delete.csv`**

```csv
email
old-project@example.com
temp-group@example.com
```

### 6-4. グループ情報確認

```bash
# 全情報（設定含む）
gam info group sales-team@example.com

# メンバー一覧付き
gam info group sales-team@example.com members
```

---

## 7. グループメンバー管理

### 7-1. メンバー追加

```bash
# 単体追加（デフォルト: member ロール）
gam update group sales-team@example.com add member user1@example.com

# ロール指定
gam update group sales-team@example.com add manager user2@example.com
gam update group sales-team@example.com add owner admin@example.com

# CSV 一括追加
gam csv ./csv/group-members-add.csv \
  gam update group "~groupemail" add "~role" "~memberemail"
```

**CSV: `csv/group-members-add.csv`**

```csv
groupemail,memberemail,role
sales-team@example.com,user1@example.com,member
sales-team@example.com,user2@example.com,manager
sales-team@example.com,admin@example.com,owner
```

#### メール配信設定の指定

```bash
gam update group announce@example.com add member delivery disabled user1@example.com
```

| 配信設定 | 説明 |
|---------|------|
| `allmail` | すべてのメールを受信（デフォルト） |
| `digest` | ダイジェスト形式で受信 |
| `daily` | 日次ダイジェスト |
| `disabled` / `nomail` | メール受信なし |

### 7-2. メンバー削除

```bash
# 単体
gam update group sales-team@example.com remove user1@example.com

# CSV 一括
gam csv ./csv/group-members-remove.csv \
  gam update group "~groupemail" remove "~memberemail"
```

**CSV: `csv/group-members-remove.csv`**

```csv
groupemail,memberemail
sales-team@example.com,user1@example.com
hr-team@example.com,user3@example.com
```

### 7-3. メンバーロール変更

```bash
# 単体
gam update group sales-team@example.com update manager user1@example.com

# CSV 一括
gam csv ./csv/group-members-update.csv \
  gam update group "~groupemail" update "~newrole" "~memberemail"
```

**CSV: `csv/group-members-update.csv`**

```csv
groupemail,memberemail,newrole
sales-team@example.com,user2@example.com,manager
hr-team@example.com,user3@example.com,owner
```

### 7-4. メンバー同期

指定したリストとメンバーシップを完全に一致させます。

```bash
# ファイルからの同期（存在しないメンバーは追加、リストにないメンバーは削除）
gam update group sales-team@example.com sync member csvfile members.csv:Email

# 追加のみ（既存メンバーは削除しない）
gam update group sales-team@example.com sync member addonly csvfile members.csv:Email

# 削除のみ（新規追加はしない）
gam update group sales-team@example.com sync member removeonly csvfile members.csv:Email
```

### 7-5. メンバー全削除（クリア）

```bash
# 全メンバーを削除
gam update group sales-team@example.com clear member

# 特定ロールのみクリア
gam update group sales-team@example.com clear manager
```

### 7-6. プレビューモード

実行前に変更内容を確認できます。

```bash
gam update group sales-team@example.com add member csvfile users.csv:Email preview
```

---

## 8. エクスポート

### 8-1. ユーザーエクスポート

```bash
# 全ユーザー・全属性
gam redirect csv ./exports/users-all.csv print users allfields

# 基本項目のみ（フィールド名は GAM エイリアスを使用）
gam redirect csv ./exports/users-basic.csv print users \
  fields primaryemail,firstname,lastname,orgunitpath,suspended

# 連絡先情報を含む
gam redirect csv ./exports/users-contact.csv print users \
  fields primaryemail,firstname,lastname,orgunitpath,suspended,phones,organizations,addresses

# 特定 OU のみ
gam redirect csv ./exports/users-sales.csv print users \
  ou "/営業部" fields primaryemail,firstname,lastname,phones,organizations
```

> **フィールド名の注意:** `print users fields` では `name.givenName` ではなく `firstname` / `lastname` 等の GAM エイリアスを使用してください。エクスポートされた CSV のヘッダーは `name.givenName` 等の API 形式になります。

### 8-2. グループエクスポート

```bash
# グループ一覧 + 全設定
gam redirect csv ./exports/groups-all.csv print groups allfields settings

# 基本項目のみ
gam redirect csv ./exports/groups-basic.csv print groups \
  fields email,name,description,directmemberscount
```

### 8-3. グループメンバーエクスポート

```bash
# 全グループのメンバー一覧
gam redirect csv ./exports/members-all.csv print group-members

# 特定グループのメンバー
gam redirect csv ./exports/members-sales.csv print group-members \
  group sales-team@example.com
```

### 8-4. OU エクスポート

```bash
gam redirect csv ./exports/orgs.csv print orgs
```

---

## 9. CSV 一括処理の基本

### 9-1. gam csv と gam loop

```bash
# 並行処理（高速、順序保証なし）
gam csv <CSVファイル> gam <コマンド> "~カラム名"

# 逐次処理（順序保証あり）
gam loop <CSVファイル> gam <コマンド> "~カラム名"
```

- `gam csv` はマルチプロセスで並行実行されるため高速
- `gam loop` は 1 行ずつ順に実行

### 9-2. 変数置換

| 記法 | 用途 | 例 |
|------|------|---|
| `~column` | カラム値をそのまま引数に展開 | `~email` → `user1@example.com` |
| `~~col~~` | テキスト内に埋め込み | `"~~first~~ ~~last~~"` → `太郎 山田` |
| `~~col~!~regex~!~repl~~` | 正規表現で加工して埋め込み | `~~email~!~@~!~ AT ~~` |

### 9-3. フィルタ

```bash
# 特定条件の行のみ処理
gam csv users.csv matchfield "department" "営業部" gam update user "~email" ...

# 特定条件の行をスキップ
gam csv users.csv skipfield "status" "退職" gam update user "~email" ...

# 行数制限
gam csv users.csv skiprows 0 maxrows 10 gam update user "~email" ...
```

### 9-4. ログ出力

```bash
gam redirect stdout ./output.log multiprocess redirect stderr stdout \
  csv users.csv gam create user "~email" ...
```

> ログにはコマンドの成功/失敗が記録されます。エラー行を特定するのに役立ちます。

### 9-5. CSV データソース

`gam csv` は以下のデータソースに対応しています:

| ソース | 説明 |
|--------|------|
| ローカルファイル | `gam csv ./users.csv gam ...` |
| 標準入力 | `gam csv - gam ...` |
| Google Sheet | `gam csv gsheet <UserGoogleSheet> gam ...` |
| Google Doc | `gam csv gdoc <UserGoogleDoc> gam ...` |
| Google Cloud Storage | `gam csv gcsdoc <BucketObjectName> gam ...` |

### 9-6. CSV の特殊文字

| 文字 | 扱い |
|------|------|
| カンマ (`,`) | フィールドがダブルクォートで囲まれる |
| ダブルクォート (`"`) | ダブルクォート内では `""` に二重化 |
| バックスラッシュ (`\`) | `csv_output_no_escape_char` 設定に依存 |

### 9-7. パフォーマンスチューニング

```ini
# gam.cfg
batch_size = 20           # 1バッチあたりの処理数
inter_batch_wait = 1      # バッチ間の待機秒数（追加操作向け）
# inter_batch_wait = 2    # 削除操作ではやや長めを推奨
```

---

## 10. サンプル CSV ファイル一覧

`csv/` ディレクトリに配置されたサンプルファイルの一覧です。

### ユーザー系（8 ファイル）

| ファイル | 用途 | 主なカラム |
|---------|------|----------|
| `users-create.csv` | ユーザー基本作成 | email, firstname, lastname, password, orgunitpath, changepassword |
| `users-create-full.csv` | 全属性ユーザー作成 | 上記 + recoveryemail, recoveryphone, workphone, mobilephone, streetaddress, locality, region, postalcode, country, orgname, title, department, costcenter, manager, employeeid, externalid, note |
| `users-update.csv` | ユーザー基本更新 | email, firstname, lastname, orgunitpath, suspended |
| `users-update-full.csv` | 全属性ユーザー更新 | users-create-full.csv と同等 + changepassword |
| `users-delete.csv` | ユーザー削除 | email |
| `users-suspend.csv` | ユーザー停止/復帰 | email |
| `users-password-reset.csv` | パスワードリセット | email, notifyemail |
| `users-move-ou.csv` | OU 一括移動 | email, newou |

### グループ系（7 ファイル）

| ファイル | 用途 | 主なカラム |
|---------|------|----------|
| `groups-create.csv` | グループ基本作成 | email, name, description |
| `groups-create-full.csv` | 全設定グループ作成 | email, name, description + 全 24 設定属性 |
| `groups-update.csv` | グループ設定更新 | email, name, description + 主要設定 |
| `groups-delete.csv` | グループ削除 | email |
| `group-members-add.csv` | メンバー追加 | groupemail, memberemail, role |
| `group-members-remove.csv` | メンバー削除 | groupemail, memberemail |
| `group-members-update.csv` | ロール変更 | groupemail, memberemail, newrole |

---

## 11. 運用パターン

### 11-1. エクスポート → 編集 → インポート

```bash
# Step 1: 現在のユーザー情報を CSV 出力
gam redirect csv ./exports/users-current.csv print users \
  fields primaryemail,firstname,lastname,orgunitpath,suspended,phones,organizations,addresses

# Step 2: CSV を Excel やスプレッドシートで編集
#   ※ エクスポート CSV のヘッダーは name.givenName 等の API 形式

# Step 3: 編集した CSV で一括更新（ヘッダー名をそのまま ~変数 で参照）
gam csv ./exports/users-current-edited.csv gam update user "~primaryEmail" \
  firstname "~name.givenName" lastname "~name.familyName" ou "~orgUnitPath"
```

### 11-2. 安全な削除フロー

```bash
# Step 1: 削除対象を確認
gam csv ./csv/users-delete.csv gam info user "~email" quick

# Step 2: まず停止（復元可能な状態にする）
gam csv ./csv/users-delete.csv gam suspend user "~email"

# Step 3: 確認後に削除
gam csv ./csv/users-delete.csv gam delete user "~email"
```

### 11-3. 新入社員の一括セットアップ

```bash
# Step 1: ユーザー作成
gam csv ./new-employees.csv gam create user "~email" \
  firstname "~firstname" lastname "~lastname" \
  password random changepassword true \
  ou "~ou" \
  notify "~manager_email"

# Step 2: グループに追加
gam csv ./new-employee-groups.csv \
  gam update group "~groupemail" add member "~email"
```

### 11-4. 退職者の処理フロー

```bash
# Step 1: アカウント停止
gam csv ./leaving.csv gam suspend user "~email"

# Step 2: 全グループから削除
gam csv ./leaving.csv gam user "~email" delete groups

# Step 3: 一定期間後に削除
gam csv ./leaving.csv gam delete user "~email"
```

### 11-5. グループ設定の一斉変更

```bash
# 全グループの外部メンバー許可を無効化
gam redirect csv ./exports/all-groups.csv print groups fields email
gam csv ./exports/all-groups.csv gam update group "~email" allowexternalmembers false
```

---

## 12. トラブルシューティング

### よくあるエラーと対処法

| 症状 | 原因 | 対処 |
|------|------|------|
| `Invalid CSV header` | CSV の先頭行がヘッダーではない | 1 行目をヘッダー行にする |
| `User not found` | メールアドレスが存在しない | CSV のメール列を再確認 |
| `Insufficient Permission` | OAuth スコープ不足 | `gam oauth create` でスコープ追加 |
| 一部行だけ失敗 | 個別データの問題 | ログファイルで失敗行を特定 |
| 空文字で属性が消える | CSV に空セルがある | 更新不要な列は CSV から削除 |
| `Invalid recovery phone` | 電話番号フォーマットエラー | E.164 形式（`+819012345678`、ハイフン不可）で指定 |
| `Invalid choice (name.givenname)` | print users のフィールド名が不正 | `name.givenName` ではなく `firstname` / `lastname` 等の GAM エイリアスを使用 |
| `Cannot restore a user suspended for abuse` | WEB_LOGIN_REQUIRED 状態 | 新規アカウントは初回ログイン完了が必要。GAM の unsuspend では復帰不可 |
| `The caller does not have permission` | 管理者権限不足 | Admin Console でスコープの委譲を確認 |
| `Invalid OAuth token` | トークンの有効期限切れ | `rm ~/.gam/oauth2.txt && gam oauth create` で再作成 |
| `WHO_CAN_VIEW_MEMBERSHIP error` | グループ設定の組み合わせが不正 | 閲覧権限は発見権限より広くできない（下記参照） |

### グループ設定の制約

以下の設定には権限の広さに関する制約があります:

```
whocandiscovergroup >= whocanviewgroup >= whocanviewmembership
```

例えば、`whocanviewmembership` を `all_in_domain_can_view` にしつつ `whocandiscovergroup` を `all_members_can_discover` にはできません（発見できないのにメンバー一覧は見えるという矛盾が生じるため）。

### OAuth 認可の再設定

```bash
# トークン削除
rm ~/.gam/oauth2.txt

# 再認可
gam oauth create
```

### ログの確認

```bash
# ログ付きで実行
gam redirect stdout ./debug.log multiprocess redirect stderr stdout \
  csv users.csv gam create user "~email" ...

# ログで失敗行を検索
grep -i "error\|fail" debug.log
```

---

## 13. 属性リファレンス

### 13-1. ユーザー基本属性

| 属性名 | 型 | 説明 | Web UI 対応 |
|--------|---|------|------------|
| `email` / `primaryemail` | EmailAddress | メールアドレス | ユーザー情報 > メール |
| `firstname` / `givenname` | String | 名 | ユーザー情報 > 名 |
| `lastname` / `familyname` | String | 姓 | ユーザー情報 > 姓 |
| `displayname` | String | 表示名 | ユーザー情報 > 表示名 |
| `password` | String / `random [N]` / `blocklogin` | パスワード | パスワード |
| `changepassword` | Boolean | 次回ログイン時にパスワード変更を強制 | パスワード > 変更を要求 |
| `ou` / `orgunitpath` | OrgUnitPath | 組織部門 | 組織部門 |
| `suspended` | Boolean | アカウント停止 | ユーザー状態 |
| `archived` | Boolean | アーカイブ済み | ユーザー状態 |
| `recoveryemail` | EmailAddress | 復旧用メール | セキュリティ > 復旧用メール |
| `recoveryphone` | String (E.164) | 復旧用電話番号（`+819012345678`、ハイフン不可） | セキュリティ > 復旧用電話 |
| `ipwhitelisted` | Boolean | IP ホワイトリスト | セキュリティ |
| `gal` | Boolean | ディレクトリに表示 | ディレクトリ設定 |
| `language` | Language | 言語設定 | 一般 > 言語 |
| `note` | String (`text_plain` / `text_html`) | メモ | ユーザー情報 > メモ |

### 13-2. ユーザー複数値属性

| 属性名 | サブフィールド | Web UI 対応 |
|--------|-------------|------------|
| `phone` | type (work/mobile/home/...), value, primary | 連絡先 > 電話番号 |
| `address` | type, streetaddress, locality, region, postalcode, country, primary | 連絡先 > 住所 |
| `organization` | type, name, title, department, costcenter, location, primary | 組織情報 |
| `relation` | type (manager/assistant/...), value | 関係者 |
| `externalid` | type (organization/account/...), value | 外部 ID |
| `employeeid` | value | 社員 ID |
| `im` | type, protocol, value, primary | IM |
| `website` | type (work/home/blog/...), value, primary | ウェブサイト |
| `location` | type, area, building, floor, section, desk | オフィス所在地 |
| `keyword` | type (mission/occupation/...), value | キーワード |
| `otheremail` | type (home/other/work), value | 追加メール |
| `sshkeys` | key, expires | SSH 公開鍵 |

### 13-3. グループ設定属性

| 属性名 | 型 | 選択肢 |
|--------|---|-------|
| **基本** | | |
| `name` | String | — |
| `description` | String | — |
| `primarylanguage` | Language | — |
| **アクセスショートカット** | | |
| `accesstype` | Enum | `public` / `team` / `announcementonly` / `restricted` |
| **投稿制御** | | |
| `whocanpostmessage` | Enum | `none_can_post` / `all_managers_can_post` / `all_members_can_post` / `all_owners_can_post` / `all_in_domain_can_post` / `anyone_can_post` |
| `allowwebposting` | Boolean | `true` / `false` |
| `memberscanpostasthegroup` | Boolean | `true` / `false` |
| `defaultsender` | Enum | `self` / `group` |
| **参加制御** | | |
| `whocanjoin` | Enum | `anyone_can_join` / `all_in_domain_can_join` / `invited_can_join` / `can_request_to_join` |
| `whocanleavegroup` | Enum | `all_members_can_leave` / `all_managers_can_leave` / `all_owners_can_leave` / `none_can_leave` |
| `whocanadd` | Enum | `all_members_can_add` / `all_managers_can_add` / `all_owners_can_add` / `none_can_add` |
| `whocaninvite` | Enum | `all_members_can_invite` / `all_managers_can_invite` / `all_owners_can_invite` / `none_can_invite` |
| `allowexternalmembers` | Boolean | `true` / `false` |
| **閲覧制御** | | |
| `whocanviewgroup` | Enum | `anyone_can_view` / `all_in_domain_can_view` / `all_members_can_view` / `all_managers_can_view` / `all_owners_can_view` |
| `whocanviewmembership` | Enum | `all_in_domain_can_view` / `all_members_can_view` / `all_managers_can_view` / `all_owners_can_view` |
| `whocancontactowner` | Enum | `anyone_can_contact` / `all_in_domain_can_contact` / `all_members_can_contact` / `all_managers_can_contact` / `all_owners_can_contact` |
| `whocandiscovergroup` | Enum | `all_members_can_discover` / `all_in_domain_can_discover` / `anyone_can_discover` |
| **モデレーション** | | |
| `messagemoderationlevel` | Enum | `moderate_all_messages` / `moderate_non_members` / `moderate_new_members` / `moderate_none` |
| `spammoderationlevel` | Enum | `allow` / `moderate` / `silently_moderate` / `reject` |
| **返信設定** | | |
| `replyto` | Enum | `reply_to_custom` / `reply_to_sender` / `reply_to_list` / `reply_to_owner` / `reply_to_ignore` / `reply_to_managers` |
| `customreplyto` | EmailAddress | — |
| **通知** | | |
| `sendmessagedenynotification` | Boolean | `true` / `false` |
| `defaultmessagedenynotificationtext` | String | — |
| **コラボレーション** | | |
| `enablecollaborativeinbox` | Boolean | `true` / `false` |
| **ディレクトリ** | | |
| `includeinglobaladdresslist` | Boolean | `true` / `false` |
| **フッター** | | |
| `includecustomfooter` | Boolean | `true` / `false` |
| `customfootertext` | String | — |
| **アーカイブ** | | |
| `archiveonly` | Boolean | `true` / `false` |
| `isarchived` | Boolean | `true` / `false` |

### 13-4. グループメンバーロール

| ロール | GAM 値 | 説明 |
|--------|--------|------|
| メンバー | `member` | 通常メンバー |
| マネージャー | `manager` | グループ管理者 |
| オーナー | `owner` | グループオーナー |

---

## 14. 公式リファレンスリンク

| カテゴリ | URL |
|---------|-----|
| **メイン Wiki** | https://github.com/taers232c/GAMADV-XTD3/wiki |
| **インストール** | https://github.com/taers232c/GAMADV-XTD3/wiki/How-to-Install-Advanced-GAM |
| **ダウンロード** | https://github.com/taers232c/GAMADV-XTD3/wiki/Downloads-Installs |
| **認可設定** | https://github.com/taers232c/GAMADV-XTD3/wiki/Authorization |
| **gam.cfg** | https://github.com/taers232c/GAMADV-XTD3/wiki/gam.cfg |
| **ユーザー管理** | https://github.com/taers232c/GAMADV-XTD3/wiki/Users |
| **ユーザー作成** | https://github.com/taers232c/GAMADV-XTD3/wiki/Users-Create |
| **ユーザー更新** | https://github.com/taers232c/GAMADV-XTD3/wiki/Users-Update |
| **ユーザー削除** | https://github.com/taers232c/GAMADV-XTD3/wiki/Users-Delete |
| **ユーザー停止** | https://github.com/taers232c/GAMADV-XTD3/wiki/Users-Suspend |
| **グループ管理** | https://github.com/taers232c/GAMADV-XTD3/wiki/Groups |
| **グループメンバー** | https://github.com/taers232c/GAMADV-XTD3/wiki/Groups-Membership |
| **CSV 一括処理** | https://github.com/taers232c/GAMADV-XTD3/wiki/Bulk-Processing |
| **CSV 特殊文字** | https://github.com/taers232c/GAMADV-XTD3/wiki/CSV-Special-Characters |
| **リリースノート** | https://github.com/taers232c/GAMADV-XTD3/releases |
| **コミュニティ** | https://groups.google.com/g/google-apps-manager |
