---
marp: true
theme: default
paginate: true
header: "演習2: HTTP Request とデータ変換"
---

# 演習2: HTTP Request とデータ変換

ホットペッパービューティーからサロン口コミを取得・整形する

---

## この演習で学ぶこと

- **HTTP Request** ノードで Web ページを取得する
- **Extract from HTML** ノードで必要なデータを抽出する
- **Edit Fields** ノードでデータを整形する
- **式（Expression）** `{{ $json.field }}` の使い方

> 演習1のワークフローに追加していきます。

---

## 解説: HTTP Request ノード

外部の URL にリクエストを送り、レスポンスを取得するノード。

| 設定 | 説明 |
|------|------|
| **URL** | リクエスト先の URL |
| **Method** | GET / POST / PUT / DELETE etc. |
| **Headers** | 追加ヘッダー（User-Agent etc.） |
| **Response Format** | レスポンスの形式 |

> 今日は **GET** で HTML ページを取得します。

---

## 解説: Extract from HTML ノード

HTML 文字列から **CSS セレクタ** を使ってデータを抽出する。

```
HTML ページ全体 → CSS セレクタで絞り込み → テキストを取得
```

例（今日使うもの）:
- `h1` → サロン名（ページの見出し）
- `.reviewRatingMeanScore` → 口コミ平均点（例: 4.53）
- `p.mT10.wwbw` → 口コミテキスト本文

> CSS セレクタはこの資料に記載済み。そのままコピペで OK。

---

## 解説: 式（Expression）

n8n では `{{ }}` の中に式を書いて、動的にデータを参照できる。

```
{{ $json.salon_name }}     ← 前のノードの出力から salon_name を参照
{{ $json.rating }}         ← rating フィールドを参照
{{ $json["field name"] }}  ← スペースを含むフィールド名の場合
```

> Edit Fields ノードで値を設定するときに使います。

---

## 解説: Edit Fields (Set) ノード

データのフィールドを **選択・リネーム・加工** するノード。

- 不要なフィールドを除外
- フィールド名を変更（英語に統一 etc.）
- 式を使って値を加工

> HTTP Request の生データを「使いやすい形」に整える役割。

---

## ハンズオン（13分）

### Step 1: HTTP Request ノードを設定

1. 演習1のワークフローで、**HTTP Request** ノードをダブルクリック
2. 以下を設定:

| 設定 | 値 |
|------|-----|
| **Method** | `GET` |
| **URL** | `https://beauty.hotpepper.jp/kr/slnH000590149/review/` |

3. **ヘッダーを追加**:
   - 「**Send Headers**」を ON にする
   - Name: `User-Agent`
   - Value: `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36`
4. **レスポンス形式を変更**:
   - 「**Options**」→「**Response**」→「**Response Format**」を `Text` に設定

---

### Step 2: テスト実行して HTML を確認

1. **「Test workflow」** をクリック
2. HTTP Request ノードをクリック → 出力パネルを確認
3. **JSON** 表示にして、大量の HTML データが取得できていることを確認

> ここで見えるのは「生の HTML」。ここから必要なデータだけ抽出するのが次のステップ。

---

### Step 3: Extract from HTML ノードを追加

1. HTTP Request の `+` ボタン → 「**HTML**」を検索して追加
2. Operation を **「Extract HTML Content」** に変更
3. Source Data: **JSON**、JSON Property: **`data`**
4. **Extraction Values**（「Add Value」で1つずつ追加）:

| Key | CSS Selector | Return Value | Return Array |
|-----|-------------|--------------|-------------|
| `salon_name` | `h1` | Text | OFF |
| `rating` | `.reviewRatingMeanScore` | Text | OFF |
| `rating_detail` | `.reviewRatingDetailList` | Text | OFF |
| `reviews` | `p.mT10.wwbw` | Text | **ON** |
| `reviewers` | `.shopInfo .b` | Text | **ON** |

> `reviews` と `reviewers` は複数あるので **Return Array を ON** にします。

---

### Step 4: テスト実行して抽出結果を確認

1. **「Test workflow」** をクリック
2. Extract from HTML ノードの出力を確認
3. `salon_name`, `rating`, `reviews` が取得できているか確認

> 生 HTML → 構造化データになった！これがデータ変換の第一歩。

---

### Step 5: Edit Fields ノードで整形

1. Extract from HTML の `+` ボタン → 「**Edit Fields (Set)**」を追加
2. 「**Manual Mapping**」モードを選択
3. フィールドを追加（各 Value は `fx` ボタンをクリックして Expression モードで入力）:

| Name | Type | Value（Expression） |
|------|------|-----|
| `salon_name` | String | `{{ $json.salon_name.replace(/の口コミ一覧.*$/, '') }}` |
| `rating` | String | `{{ $json.rating }}` |
| `rating_detail` | String | `{{ $json.rating_detail }}` |
| `reviews` | String | `{{ $json.reviews.slice(0, 10).join('\n---\n') }}` |
| `reviewers` | String | `{{ $json.reviewers.slice(0, 10).join(', ') }}` |

4. **「Include Other Input Fields」** を **OFF** のまま
   - 不要なフィールドを除外し、きれいなデータだけ残す

---

### Step 6: 最終確認

1. **「Test workflow」** をクリック
2. Edit Fields ノードの出力を確認（期待される結果）:
   - `salon_name`: カルフールノア 北千住店(Carrefour noa)
   - `rating`: 4.53
   - `rating_detail`: 雰囲気 4.5 接客サービス 4.5 技術・仕上がり 4.5 メニュー・料金 4.7
   - `reviews`: 口コミテキストが `---` 区切りで結合
   - `reviewers`: レビュアー名がカンマ区切り
3. **Table** 表示と **JSON** 表示を切り替えて確認

---

## 観察ポイント

- [ ] HTTP Request で HTML ページを取得できた
- [ ] Extract from HTML でサロン名・評価・口コミが抽出できた
- [ ] Edit Fields でフィールドが整形できた
- [ ] 各ノードの入力 vs 出力の違いを確認できた

> ✅ 全部チェックできたら、演習3に進んでください。

---

## トラブルシュート

| 症状 | 対処 |
|------|------|
| HTTP Request で 403 エラー | 「Send Headers」が ON か確認。User-Agent の値を再確認 |
| Extract from HTML で空のデータ | JSON Property が `data` になっているか確認。CSS セレクタをコピペし直す |
| `reviews` が配列でなく文字列 | Return Array が ON になっているか確認 |
| 式エディタが開かない | フィールドの右端にある `fx` ボタンをクリック |
| データが文字化け | HTTP Request の Response Format が `Text` になっているか確認 |

### フォールバック（スクレイピングが失敗した場合）

講師の指示で **Code ノード** に差し替え、以下の模擬データを使用します:

```javascript
return [{
  json: {
    salon_name: "カルフールノア 北千住店(Carrefour noa)",
    rating: "4.53",
    rating_detail: "雰囲気 4.5 接客サービス 4.5 技術・仕上がり 4.5 メニュー・料金 4.7",
    reviews: "綺麗にあげていただきました！\n---\n綺麗にカールされ、満足です。\n---\nいつも利用させていただいております！予約も取りやすくありがたいです！\n---\n最後の美容液が少なかったのかまつ毛が乾燥していて少し残念でした。",
    reviewers: "ymさん, rurippeさん, なつみさん, ちびたんくさん"
  }
}];
```

---

## 演習3へ

`exercises/03-ai-report.md` を開いてください

> 今のワークフローをそのまま使います。AI ノードを追加するだけ！
