# rental-shacho.jp

レンタル社長 LP。静的HTML 1枚。GitHub Pages で公開。

## ファイル

| ファイル | 役割 |
|---|---|
| `index.html` | LP本体。CSS・計測・トッピングの選択と見積もり・フォーム送信のJSをすべて内包 |
| `og-image.jpg` | OGP/Twitter カード用画像（1200×630）。`<meta property="og:image">` から絶対URLで参照 |
| `profile.jpg` | 自己紹介の写真（720×720）。元の高解像度 jpg はリポジトリに入れない（.gitignore 済み） |
| `CNAME` | GitHub Pages に独自ドメインを教えるファイル。中身は `rental-shacho.jp` の1行 |
| `Code.gs` | フォームの受け口（Google Apps Script）。**リポジトリには置かず**、スプレッドシート側の Apps Script に貼る |

## 公開までの順番

### 1. GAS を先に動かす
1. 新しいスプレッドシートを作る → 拡張機能 → Apps Script → `Code.gs` を貼る
2. プロジェクトの設定 → スクリプト プロパティ に `NOTIFY_TO`、`SLACK_WEBHOOK_URL` を登録。Apps Script をシートから開かず単体で作った場合は `SPREADSHEET_ID`（シートURLの `/d/` と `/edit` の間）も必須
3. エディタから `testNotify()` を実行 → シート・メール・Slack の3経路が通ることを確認
4. デプロイ → 新しいデプロイ → ウェブアプリ → 実行ユーザー「自分」／アクセス「全員」 → URL をメモ

### 2. GA4 を作る
1. GA4 プロパティを新規作成（ウェブ、URL は `https://rental-shacho.jp`）
2. データストリーム → 拡張計測 → **フォームの操作をオフ**（自前の `form_start` / `generate_lead` と二重になるため）
3. 測定ID `G-…` をメモ
4. 公開後、イベントが流れ始めてから：管理 → イベント → `generate_lead` を「キーイベントとしてマーク」／カスタム定義 → イベントスコープのカスタムディメンションを登録（一覧は下の「計測イベント」）

### 3. index.html の差し替え箇所（2か所）
- `G-XXXXXXXXXX`（2か所、同じ値）→ GA4 の測定ID
- `https://script.google.com/macros/s/XXXXXXXXXXXXXXXX/exec` → GAS のウェブアプリURL

### 4. GitHub
1. リポジトリを作る（public でも private でも可。Pages は private でも Free プランで使えるようになっている）
2. `index.html`、`CNAME`、`README.md` を push（`main` ブランチ直下）
3. Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save
4. 同じ画面の Custom domain に `rental-shacho.jp` が入っていることを確認（CNAME ファイルがあれば自動で入る）

### 5. DNS（ドメインを取ったレジストラ側）
apex ドメインなので A レコードで GitHub Pages の IP を4つ。

```
A     @    185.199.108.153
A     @    185.199.109.153
A     @    185.199.110.153
A     @    185.199.111.153
CNAME www  <GitHubユーザー名>.github.io
```

IPv6 も足すなら AAAA で `2606:50c0:8000::153` 〜 `2606:50c0:8003::153` の4つ。

DNS が通ると GitHub 側で「DNS check successful」になり、少し待つと証明書が発行される。そうしたら Settings → Pages → **Enforce HTTPS** にチェック。

### 6. 公開後の確認
- `https://rental-shacho.jp/` が開く（`http://` が `https://` に飛ぶ）
- GA4 のリアルタイムで `page_view` が出る
- スマホ幅でフォームまでスクロールして崩れていない
- フォームをテスト送信 → シート・メール・Slack に届く → 画面が「受け付けました」に変わる → GA4 リアルタイムに `generate_lead` が出る
- ハニーポットの確認：DevTools で `#f-website` に何か入れて送信 → 「受け付けました」は出るが、シートには増えない
- トッピングの確認：「1時間だけ」を足して数量を2にする → 画面下の帯に「単発 合計 24,000円（税別）」→「この内容で相談する」→ フォームに選択が入る → 送信 → シートの右端の列（ご希望〜はじめての利用）に値が入り、メールと Slack に同じ内容が出る

## 更新のしかた
`index.html` を直して push するだけ。1〜2分で反映。
GAS を直したときは「デプロイを管理 → 編集 → 新バージョン」（新しいデプロイにしない。URLが変わる）。

## 料金のしくみ（トッピング制）
登録0円、はじめの1回、要るときに足すトッピング（時間・期間・場面・月額）。ページ上で選ぶと合計が出て、そのままフォームに引き継がれる。決済はしない。合計は目安で、最終金額は請求時に確定する。

### 価格を変えるとき
価格が書いてあるのは `index.html` の2か所だけ。JavaScript と `Code.gs` に価格は書いていない。

1. **トッピングの行**（`<div class="topping" …>`）
   - `data-price`（整数・税別・円）。これが正本で、合計の計算に使う
   - 同じ行の表示 `<p class="t-price"><b>7,000</b>…`。`data-price` とそろえる。食い違うとブラウザのコンソールに警告が出る
2. **ヒーローの価格行**「登録0円・はじめては 17,000円（税別）から・月額もあります」。17,000円は、はじめての方の最初の支払い＝はじめの1回（`T0`）＋ いちばん安い時間トッピング（`T1`）の合計。どちらかの価格を変えたら直す。食い違うとブラウザのコンソールに警告が出る

### トッピングを足す・変える・やめるとき
- `index.html`：行を足す／消す。`data-id`（ID）／`data-group`（`first` `time` `period` `scene` `monthly`）／`data-price`／`data-max`（数量上限。2以上だと数量ボタンが出る）。操作ボタンと合計は JavaScript が行から後付けするので、JavaScript は直さない
- `Code.gs`：`TOPPINGS` に同じ ID・名称・数量上限を書く（`monthly` の行は `monthly: true`）。直したら再デプロイ。ここが古いままでも申込は受け付けるが、通知とシートの「選んだトッピング」に【要確認】が付く
- 決まり：`data-group="first"` の行は「はじめての利用です」が ON で、ほかに1件でも選ばれていれば自動で付く（外せない）。`monthly` は同時に1つだけ

### フォームが送る項目
| name | 内容 |
|---|---|
| `name` `company` `email` `issue` | お名前・会社名・メールアドレス・いま止まっている判断 |
| `lead_type` | ご希望。`talk`（まず30分、話を聞く）／`register`（登録したい）／`topping`（トッピングを申し込みたい） |
| `toppings` | 選んだトッピングの ID と数量。例 `T0x1,T1x2` |
| `toppings_label` | 同じ内容の表示用。例「会社を把握する回 ×1、1時間だけ ×2」 |
| `estimate_once` | 単発合計（整数・税別） |
| `estimate_monthly` | 月額（整数・税別。なければ 0） |
| `is_first` | はじめての利用なら `1`、そうでなければ `0` |
| `website` | スパム対策の隠し項目 |
| `referrer` `ua` | 送信時に JavaScript が足す |

旧フォームの `plan`（気になっているプラン）は廃止した。

## トッピング制への切り替え手順（GAS・シート・GA4）
`Code.gs` はリポジトリに入れていない（.gitignore 済み）ので、push しても GAS は変わらない。手で貼り替える。
**GAS を先に、ページを後に** 出す。逆の順でも申込は受け付けるが、GAS を更新するまでの間、ご希望・トッピング・金額がシートにも通知にも残らない。

1. Apps Script のプロジェクトを開く。場所がわからないときは https://script.google.com/home の「自分のプロジェクト」か「実行数」（`doPost` の行）から探す。右上のアカウントが作ったときのものと違うと出てこない。シートから作った場合は、スプレッドシートの 拡張機能 → Apps Script でも開ける
2. 手元の `Code.gs` の中身で、エディタの `Code.gs` を丸ごと置き換えて保存
3. エディタから `testNotify()` を実行 → シートに1行増え、メールと Slack に「ご希望／選んだトッピング／単発合計／月額」が出ることを確認（増えたテスト行は消してよい）
4. 「デプロイ」→「デプロイを管理」→ 既存のデプロイの鉛筆アイコン（編集）→ バージョン「新バージョン」→「デプロイ」。**「新しいデプロイ」は使わない**（URL が変わり、フォームの送信先と合わなくなる）
5. ブラウザで exec URL を開き、`{"ok":true,"service":"rental-shacho-form"}` が出ることを確認
6. `feature/topping-model` を `main` に入れて push（ページの公開）
7. 公開されたページからテスト送信して、「公開後の確認」のトッピングの項目を確かめる

### スプレッドシートに増える列
既存の8列（受信日時／お名前／会社名／メール／プラン／止まっている判断／リファラ／UA）の並びは変えない。次の6列を右端に足す。

| 列名 | 中身 |
|---|---|
| ご希望 | まず30分、話を聞く（無料）／登録したい（0円）／トッピングを申し込みたい |
| 選んだトッピング | 例「会社を把握する回 ×1、1時間だけ ×2」。ID か数量が妥当でないときは先頭に【要確認】 |
| トッピングID | 例 `T0x1,T1x2` |
| 単発合計（税別） | ページ上の目安。トッピングを選んでいないときは空 |
| 月額（税別） | 同上 |
| はじめての利用 | はい／いいえ |

- 見出しは手で足さなくてよい。最初の送信（または `testNotify()`）のときに、1行目の右端へ自動で足す。すでに右側に自分で列を足していても、その列には書き込まず、さらに右に足す
- 先に手で足す場合は、上の列名と一字一句同じにする（名前で列を探している）
- 「プラン」列は残る。新しいフォームからの送信では空になる
- 金額は GAS では再計算しない。確かめるのは、ID が存在するか、数量が上限内か、月額が1つまでか、だけ

## 計測イベント（GA4）
| イベント | 発火 | パラメータ |
|---|---|---|
| `cta_click` | CTA を押した | `location`（`nav` `hero` `contact`） |
| `section_view` | セクションが50%以上見えた（1回だけ） | `section`（`hero` `who` `what` `flow` `toppings` `report` `terms` `person` `contact`） |
| `topping_add` | トッピングを足した／数量を1つ増やした | `topping_id`、`topping_group` |
| `topping_remove` | 外した／数量を1つ減らした | `topping_id`、`topping_group` |
| `estimate_to_form` | 「この内容で相談する」を押した | `topping_ids`、`estimate_once`、`estimate_monthly` |
| `form_start` | フォームに最初に触れた | なし |
| `generate_lead`（キーイベント） | 送信成功 | `lead_type`、`topping_ids`、`estimate_once`、`estimate_monthly` |
| `form_error` | 送信失敗 | `reason` |

- 自動で付く「はじめの1回」では `topping_add` / `topping_remove` を出さない（利用者の操作ではないため）。`topping_ids` には含まれる
- 氏名・会社名・メールアドレス・自由記述はパラメータに入れない
- 旧 `plan_click`（プランのカードを押した）は、カードごと廃止。`generate_lead` の `plan` は `lead_type` と `topping_ids` に置き換えた
- `section_view` の `section` は、`plans` が `toppings` に変わり、`flow`（しくみ）が増えた
- カスタム定義に登録するもの：イベントスコープのカスタムディメンション `section`、`lead_type`、`topping_id`、`topping_group`、`topping_ids`。金額を集計したければカスタム指標 `estimate_once`、`estimate_monthly`（単位：標準）。旧 `plan` はアーカイブしてよい

## フォームが「送信に失敗しました」になるとき
- GAS が `{"ok":false,"error":"server_error"}` を返している＝シート追記で落ちている。Apps Script の「実行数」で `doPost` のエラー内容を見る
- 単体プロジェクトで作っていて `SPREADSHEET_ID` 未設定 → スクリプト プロパティに追加して新バージョンで再デプロイ
- `testNotify()` を一度も実行していない → 実行して権限を承認してから再デプロイ
- 生存確認：ブラウザで GAS の exec URL を開くと `{"ok":true,"service":"rental-shacho-form"}` が出る
