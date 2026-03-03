# GAM CSV 一括操作リファレンス

GAMADV-XTD3 (GAM7) のネイティブ CSV 操作によるユーザー改廃・グループ改廃の完全リファレンス。

---

## 基本構文

```bash
# 並行処理（高速）
gam csv <CSVファイル> gam <コマンド> "~カラム名"

# 逐次処理（順序保証）
gam loop <CSVファイル> gam <コマンド> "~カラム名"

# ログ出力付き
gam redirect stdout ./output.log multiprocess redirect stderr stdout \
  csv <CSVファイル> gam <コマンド> "~カラム名"
```

### 変数置換

| 記法 | 用途 | 例 |
|---|---|---|
| `~column` | カラム値をそのまま引数に | `~email` → `user@example.com` |
| `~~col~~` | テキスト内に埋め込み | `"~~first~~ ~~last~~"` → `太郎 山田` |
| `~~col~!~regex~!~repl~~` | 正規表現で加工 | `~~email~!~@~!~ AT ~~` |

### フィルタ

```bash
# 特定条件の行のみ処理
gam csv users.csv matchfield "status" "Active" gam ...

# 特定条件の行をスキップ
gam csv users.csv skipfield "department" "退職者" gam ...

# 行数制限
gam csv users.csv skiprows 0 maxrows 10 gam ...
```

---

## 1. ユーザー管理

### 1-1. ユーザー一括作成

```bash
gam redirect stdout ./create-users.log multiprocess redirect stderr stdout \
  csv ./csv/users-create.csv \
  gam create user "~email" \
    firstname "~firstname" \
    lastname "~lastname" \
    password "~password" \
    ou "~orgunitpath" \
    changepassword "~changepassword"
```

**CSV ファイル: `csv/users-create.csv`**

→ 「基本属性」のみの最小構成。全属性版は `csv/users-create-full.csv` を参照。

#### 全属性版（WEB UI 完全対応）

```bash
gam redirect stdout ./create-users-full.log multiprocess redirect stderr stdout \
  csv ./csv/users-create-full.csv \
  gam create user "~email" \
    firstname "~firstname" \
    lastname "~lastname" \
    password "~password" \
    ou "~orgunitpath" \
    changepassword "~changepassword" \
    recoveryemail "~recoveryemail" \
    recoveryphone "~recoveryphone" \
    phone type work value "~workphone" primary \
    phone type mobile value "~mobilephone" notprimary \
    address type work streetaddress "~streetaddress" locality "~locality" region "~region" postalcode "~postalcode" country "~country" primary \
    organization type work name "~orgname" title "~title" department "~department" costcenter "~costcenter" primary \
    relation manager "~manager" \
    employeeid "~employeeid" \
    externalid organization "~externalid" \
    note text_plain "~note"
```

### 1-2. ユーザー一括更新

```bash
gam redirect stdout ./update-users.log multiprocess redirect stderr stdout \
  csv ./csv/users-update.csv \
  gam update user "~email" \
    firstname "~firstname" \
    lastname "~lastname" \
    ou "~orgunitpath" \
    suspended "~suspended"
```

#### 全属性版

```bash
gam redirect stdout ./update-users-full.log multiprocess redirect stderr stdout \
  csv ./csv/users-update-full.csv \
  gam update user "~email" \
    firstname "~firstname" \
    lastname "~lastname" \
    ou "~orgunitpath" \
    suspended "~suspended" \
    recoveryemail "~recoveryemail" \
    recoveryphone "~recoveryphone" \
    phone type work value "~workphone" primary \
    phone type mobile value "~mobilephone" notprimary \
    address type work streetaddress "~streetaddress" locality "~locality" region "~region" postalcode "~postalcode" country "~country" primary \
    organization type work name "~orgname" title "~title" department "~department" costcenter "~costcenter" primary \
    relation manager "~manager" \
    employeeid "~employeeid" \
    externalid organization "~externalid" \
    note text_plain "~note" \
    changepassword "~changepassword"
```

**注意:** 空のカラムがある場合、その属性は空文字に更新されます。更新不要な属性は CSV から列ごと削除してください。

### 1-3. ユーザー一括削除

```bash
gam redirect stdout ./delete-users.log multiprocess redirect stderr stdout \
  csv ./csv/users-delete.csv \
  gam delete user "~email"
```

### 1-4. ユーザー一括停止/復帰

```bash
# アカウント停止
gam csv ./csv/users-suspend.csv gam suspend user "~email"

# アカウント復帰
gam csv ./csv/users-suspend.csv gam unsuspend user "~email"
```

### 1-5. ユーザー情報エクスポート（更新用CSV生成）

```bash
# 全ユーザーの全属性を CSV 出力
gam redirect csv ./exports/users-all.csv print users allfields

# 特定フィールドのみ（※フィールド名はGAMエイリアスを使用）
gam redirect csv ./exports/users-basic.csv print users \
  fields primaryemail,firstname,lastname,orgunitpath,suspended,phones,organizations,addresses

# OU で絞り込み
gam redirect csv ./exports/users-sales.csv print users \
  ou "/営業部" fields primaryemail,name,orgunitpath,phones,organizations
```

---

## 2. グループ管理

### 2-1. グループ一括作成

```bash
gam redirect stdout ./create-groups.log multiprocess redirect stderr stdout \
  csv ./csv/groups-create.csv \
  gam create group "~email" \
    name "~name" \
    description "~description"
```

#### 全設定版

```bash
gam redirect stdout ./create-groups-full.log multiprocess redirect stderr stdout \
  csv ./csv/groups-create-full.csv \
  gam create group "~email" \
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

### 2-2. グループ設定一括更新

```bash
gam redirect stdout ./update-groups.log multiprocess redirect stderr stdout \
  csv ./csv/groups-update.csv \
  gam update group "~email" \
    name "~name" \
    description "~description" \
    whocanpostmessage "~whocanpostmessage" \
    whocanjoin "~whocanjoin" \
    whocanviewgroup "~whocanviewgroup" \
    allowexternalmembers "~allowexternalmembers" \
    enablecollaborativeinbox "~enablecollaborativeinbox" \
    includeinglobaladdresslist "~includeinglobaladdresslist"
```

### 2-3. グループ一括削除

```bash
gam redirect stdout ./delete-groups.log multiprocess redirect stderr stdout \
  csv ./csv/groups-delete.csv \
  gam delete group "~email"
```

### 2-4. グループメンバー一括追加

```bash
gam redirect stdout ./add-members.log multiprocess redirect stderr stdout \
  csv ./csv/group-members-add.csv \
  gam update group "~groupemail" add "~role" "~memberemail"
```

### 2-5. グループメンバー一括削除

```bash
gam redirect stdout ./remove-members.log multiprocess redirect stderr stdout \
  csv ./csv/group-members-remove.csv \
  gam update group "~groupemail" remove "~memberemail"
```

### 2-6. グループメンバーロール変更

```bash
gam redirect stdout ./update-members.log multiprocess redirect stderr stdout \
  csv ./csv/group-members-update.csv \
  gam update group "~groupemail" update "~newrole" "~memberemail"
```

### 2-7. グループ情報エクスポート（更新用CSV生成）

```bash
# グループ一覧 + 全設定
gam redirect csv ./exports/groups-all.csv print groups allfields settings

# メンバー一覧
gam redirect csv ./exports/group-members.csv print group-members
```

---

## 3. 属性リファレンス

### 3-1. ユーザー基本属性 (UserBasicAttribute)

| 属性名 | 型 | 説明 | Web UI 対応 |
|---|---|---|---|
| `email` / `primaryemail` | EmailAddress | メインのメールアドレス | ユーザー情報 > メール |
| `firstname` / `givenname` | String | 名 | ユーザー情報 > 名 |
| `lastname` / `familyname` | String | 姓 | ユーザー情報 > 姓 |
| `displayname` | String | 表示名 | ユーザー情報 > 表示名 |
| `password` | String/random | パスワード | パスワード |
| `changepassword` | Boolean | 次回ログイン時にパスワード変更を強制 | パスワード > 変更を要求 |
| `ou` / `orgunitpath` | OrgUnitPath | 組織部門 | 組織部門 |
| `suspended` | Boolean | アカウント停止 | ユーザー状態 |
| `archived` | Boolean | アーカイブ済み | ユーザー状態 |
| `recoveryemail` | EmailAddress | 復旧用メール | セキュリティ > 復旧用メール |
| `recoveryphone` | String (E.164) | 復旧用電話番号（`+819012345678` 形式、ハイフン不可） | セキュリティ > 復旧用電話 |
| `ipwhitelisted` | Boolean | IP ホワイトリスト | セキュリティ |
| `gal` | Boolean | ディレクトリに表示 | ディレクトリ設定 |
| `language` | Language | 言語設定 | 一般 > 言語 |
| `gender` | Enum | 性別 | プロフィール |
| `note` | String (text_plain/text_html) | メモ | ユーザー情報 > メモ |

### 3-2. ユーザー複数値属性 (UserMultiAttribute)

| 属性名 | 型 | サブフィールド | Web UI 対応 |
|---|---|---|---|
| `phone` | 複数 | type(work/mobile/home/...), value, primary | 連絡先 > 電話番号 |
| `address` | 複数 | type, streetaddress, locality, region, postalcode, country, primary | 連絡先 > 住所 |
| `organization` | 複数 | type, name, title, department, costcenter, location, domain, symbol, fulltimeequivalent, primary | 組織情報 |
| `relation` | 複数 | type(manager/assistant/...), value | 関係者 |
| `externalid` | 複数 | type(organization/account/...), value | 外部 ID |
| `employeeid` | 単一 | value | 社員 ID |
| `im` | 複数 | type, protocol, value, primary | IM |
| `website` | 複数 | type(work/home/blog/...), value, primary | ウェブサイト |
| `location` | 複数 | type, area, building, floor, section, desk | オフィス所在地 |
| `keyword` | 複数 | type(mission/occupation/...), value | キーワード |
| `otheremail` | 複数 | type(home/other/work), value | 追加メール |
| `posix` | 複数 | username, uid, gid, home, shell, gecos | POSIX |
| `sshkeys` | 複数 | key, expires | SSH 公開鍵 |
| `manager` | 単一 | value (email) | 上司 |

### 3-3. グループ設定属性 (GroupSettingsAttribute)

| 属性名 | 型 | 選択肢 | Web UI 対応 |
|---|---|---|---|
| `name` | String | — | グループ名 |
| `description` | String | — | 説明 |
| `primarylanguage` | Language | — | 主言語 |
| **アクセスショートカット** | | | |
| `accesstype` | Enum | public / team / announcementonly / restricted | アクセスタイプ（一括設定） |
| **投稿制御** | | | |
| `whocanpostmessage` | Enum | none_can_post / all_managers_can_post / all_members_can_post / all_owners_can_post / all_in_domain_can_post / anyone_can_post | 投稿できるユーザー |
| `allowwebposting` | Boolean | true / false | ウェブ経由の投稿 |
| `memberscanpostasthegroup` | Boolean | true / false | グループとして投稿 |
| `defaultsender` | Enum | self / group | デフォルトの送信者 |
| **参加制御** | | | |
| `whocanjoin` | Enum | anyone_can_join / all_in_domain_can_join / invited_can_join / can_request_to_join | 参加できるユーザー |
| `whocanleavegroup` | Enum | all_members_can_leave / all_managers_can_leave / all_owners_can_leave / none_can_leave | 退出可能なユーザー |
| `whocanadd` | Enum | all_members_can_add / all_managers_can_add / all_owners_can_add / none_can_add | メンバー追加 |
| `allowexternalmembers` | Boolean | true / false | 外部メンバーを許可 |
| **閲覧制御** | | | |
| `whocanviewgroup` | Enum | anyone_can_view / all_in_domain_can_view / all_members_can_view / all_managers_can_view / all_owners_can_view | グループ閲覧 |
| `whocanviewmembership` | Enum | all_in_domain_can_view / all_members_can_view / all_managers_can_view / all_owners_can_view | メンバー一覧閲覧 |
| `whocancontactowner` | Enum | anyone_can_contact / all_in_domain_can_contact / all_members_can_contact / all_managers_can_contact / all_owners_can_contact | オーナーへの連絡 |
| `whocandiscovergroup` | Enum | all_members_can_discover / all_in_domain_can_discover / anyone_can_discover | グループの検出 |
| **モデレーション** | | | |
| `messagemoderationlevel` | Enum | moderate_all_messages / moderate_non_members / moderate_new_members / moderate_none | メッセージの承認 |
| `spammoderationlevel` | Enum | allow / moderate / silently_moderate / reject | スパムフィルタ |
| **返信設定** | | | |
| `replyto` | Enum | reply_to_custom / reply_to_sender / reply_to_list / reply_to_owner / reply_to_ignore / reply_to_managers | 返信先 |
| `customreplyto` | EmailAddress | — | カスタム返信先 |
| **通知** | | | |
| `sendmessagedenynotification` | Boolean | true / false | 拒否通知の送信 |
| `defaultmessagedenynotificationtext` | String | — | 拒否通知テキスト |
| **コラボレーション** | | | |
| `enablecollaborativeinbox` | Boolean | true / false | 共同トレイ |
| **ディレクトリ** | | | |
| `includeinglobaladdresslist` | Boolean | true / false | ディレクトリに表示 |
| **フッター** | | | |
| `includecustomfooter` | Boolean | true / false | カスタムフッター |
| `customfootertext` | String | — | フッターテキスト |
| **アーカイブ** | | | |
| `archiveonly` | Boolean | true / false | アーカイブ専用 |
| `isarchived` | Boolean | true / false | アーカイブ済み |

### 3-4. グループメンバーロール

| ロール | GAM値 | 説明 |
|---|---|---|
| メンバー | `member` | 通常メンバー |
| マネージャー | `manager` | 管理者 |
| オーナー | `owner` | オーナー |

---

## 4. 運用パターン

### 4-1. エクスポート → 編集 → インポート

```bash
# Step 1: 現在のユーザー情報をCSV出力（※フィールド名はGAMエイリアスを使用）
gam redirect csv ./exports/users-current.csv print users \
  fields primaryemail,firstname,lastname,orgunitpath,suspended,phones,organizations,addresses

# Step 2: CSVを編集（Excel/スプレッドシート等）
# ※ エクスポートCSVのヘッダーは name.givenName 等のAPI形式になる

# Step 3: 編集したCSVで一括更新（ヘッダー名をそのまま ~変数 で参照）
gam csv ./exports/users-current-edited.csv gam update user "~primaryEmail" \
  firstname "~name.givenName" lastname "~name.familyName" ou "~orgUnitPath"
```

### 4-2. 安全な削除フロー

```bash
# Step 1: 削除対象を確認（dry-run 的な使い方）
gam csv ./csv/users-delete.csv gam info user "~email" quick

# Step 2: まず停止
gam csv ./csv/users-delete.csv gam suspend user "~email"

# Step 3: 確認後に削除
gam csv ./csv/users-delete.csv gam delete user "~email"
```

### 4-3. パスワード一括リセット（ログ付き）

```bash
gam redirect stdout ./password-reset.log multiprocess redirect stderr stdout \
  csv ./csv/users-password-reset.csv \
  gam update user "~email" password random changepassword true \
  notify "~notifyemail"
```

### 4-4. OU 一括移動

```bash
gam csv ./csv/users-move-ou.csv gam update user "~email" ou "~newou"
```

---

## 5. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| `Invalid CSV header` | CSV の先頭行がヘッダーではない | 1行目をヘッダー行にする |
| `User not found` | メールアドレスが間違っている | CSV のメール列を再確認 |
| `Insufficient Permission` | OAuth スコープ不足 | `gam oauth create` でスコープ追加 |
| 一部行だけ失敗 | 個別データの問題 | ログファイルで失敗行を確認 |
| 空文字で属性が消える | CSV の空セル | 更新不要な列はCSVから削除 |
| `Invalid recovery phone` | recoveryphone のフォーマットエラー | E.164 形式（`+819012345678`、ハイフンなし）で指定。Google が実在確認するためダミー番号は不可 |
| `Invalid choice (name.givenname)` | print users のフィールド名が不正 | `name.givenName` ではなく `firstname` / `lastname` 等のGAMエイリアスを使用 |

---

## 6. 参考リンク

- [GAMADV-XTD3 Wiki](https://github.com/taers232c/GAMADV-XTD3/wiki)
- [Bulk Processing](https://github.com/taers232c/GAMADV-XTD3/wiki/Bulk-Processing)
- [Users](https://github.com/taers232c/GAMADV-XTD3/wiki/Users)
- [Groups](https://github.com/taers232c/GAMADV-XTD3/wiki/Groups)
