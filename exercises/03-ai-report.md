---
marp: true
theme: default
paginate: true
header: "演習3: AI レポート生成"
---

# 演習3: AI レポート生成

口コミデータを AI で分析し、レポートを自動生成する

---

## この演習で学ぶこと

- **Basic LLM Chain** ノードで AI を呼び出す
- **OpenRouter Chat Model** のクレデンシャル設定
- **プロンプト** にデータを注入する方法（`{{ $json.field }}`）
- プロンプトの変更で出力がどう変わるか

> 演習2で整形した口コミデータを、AI に分析させます。

---

## 解説: n8n の AI ノード

| ノード | 用途 |
|--------|------|
| **Basic LLM Chain** | プロンプト → LLM → テキスト出力（今日はこれ） |
| **AI Agent** | LLM + ツール呼び出し（発展的） |
| **Chat Model** | LLM の接続設定（OpenRouter, OpenAI, Anthropic etc.） |

> 今日は **Basic LLM Chain** で「データを渡して → レポートを返してもらう」パターン。

---

## 解説: OpenRouter

- 複数の LLM（GPT-4, Claude, Gemini etc.）を **1つの API** で使えるゲートウェイ
- 今日は講師が配布するクレデンシャルを使用
- n8n には **OpenRouter Chat Model** ノードが標準搭載

> API キーの準備は不要。講師の指示に従ってください。

---

## 解説: プロンプトへのデータ注入

n8n の式 `{{ }}` を使って、ワークフローのデータをプロンプトに埋め込める。

```
以下のサロン口コミを分析してください。

サロン名: {{ $json.salon_name }}
総合評価: {{ $json.rating }}
口コミ: {{ $json.reviews }}
```

> プロンプトが「テンプレート」、`{{ }}` が「穴埋め」のイメージ。

---

## ハンズオン（12分）

### Step 1: OpenRouter クレデンシャル設定

1. n8n エディタ左メニュー → **「Credentials」**
2. **「Add Credential」** をクリック
3. **「OpenRouter」** を検索して選択
4. 以下を設定:

| 設定 | 値 |
|------|-----|
| **API Key** | （講師が配布したキー） |

5. **「Save」** をクリック

---

### Step 2: Basic LLM Chain ノードを追加

1. ワークフローに戻る
2. Edit Fields ノードの `+` ボタン → 「**Basic LLM Chain**」を検索して追加
3. ノードの設定パネルが開く

---

### Step 3: Chat Model を接続

1. Basic LLM Chain のパネル内、下部の **「Chat Model」** の `+` ボタンをクリック
2. **「OpenRouter Chat Model」** を選択
3. 以下を設定:

| 設定 | 値 |
|------|-----|
| **Credential** | Step 1 で作成した OpenRouter クレデンシャル |
| **Model** | `openai/gpt-4.1-mini`（講師指定） |

> Chat Model は Basic LLM Chain の「下側」にぶら下がる形で接続されます。

---

### Step 4: プロンプトを設定

1. Basic LLM Chain の設定パネルに戻る
2. **「Source for Prompt」** を **「Define below」** に変更
3. 「**Prompt (User Message)**」フィールドに以下を入力:

```
以下のサロン口コミデータを分析し、日本語でレポートを作成してください。

サロン名: {{ $json.salon_name }}
総合評価: {{ $json.rating }}
評価詳細: {{ $json.rating_detail }}
口コミ投稿者: {{ $json.reviewers }}

口コミ:
{{ $json.reviews }}

以下の観点でレポートを作成:
1. 総合評価サマリー（2-3文）
2. お客様が評価しているポイント（箇条書き3-5個）
3. 改善が望まれる点（箇条書き、あれば）
4. このサロンを勧めるターゲット層
```

> **重要**: 入力欄の右側にある `fx` ボタンをクリックして **Expression モード** に切り替えてから入力してください。`{{ }}` 内の式が正しく評価されるようになります。

---

### Step 5: テスト実行

1. **「Test workflow」** をクリック
2. 全ノードが順番に実行される（AI の処理に数秒かかります）
3. **Basic LLM Chain** ノードの出力を確認
   - AI が生成した分析レポートが `text` フィールドに表示される

期待される出力例:
> **総合評価サマリー**: カルフールノア 北千住店は総合評価4.53と非常に高い...
> **評価ポイント**: 仕上がりが綺麗、接客が丁寧、価格が良心的...

---

### Step 6: プロンプトを変更してみよう

プロンプトの最後の部分を変えて、異なる出力を試してみましょう。

**パターンA: SNS 投稿文**
```
上記の口コミデータをもとに、このサロンの魅力を伝える
Instagram 投稿文（150文字以内）を作成してください。
ハッシュタグも3つ付けてください。
```

**パターンB: 英語レポート**
```
Based on the review data above, create a brief English report
covering strengths, areas for improvement, and target audience.
```

---

### Step 7: 再実行して比較

1. プロンプトを変更したら **「Test workflow」** をクリック
2. 出力がどう変わったか確認

> プロンプトを変えるだけで、同じデータから全く違うアウトプットが作れる。

---

## 発展（時間があれば）

### AI Agent に差し替え

1. Basic LLM Chain を削除
2. **AI Agent** ノードを追加
3. Chat Model を接続（同じクレデンシャル）
4. **Tool** として「**Calculator**」を追加
5. プロンプト:
   ```
   サロンの口コミデータを分析してください。
   口コミの平均文字数も計算してください。
   {{ $json.reviews }}
   ```

> AI Agent は **ツールを使って自律的に処理** できる。LLM Chain との違いを体感。

---

## 観察ポイント

- [ ] OpenRouter クレデンシャルを設定できた
- [ ] Basic LLM Chain で AI レポートが生成された
- [ ] プロンプトを変えて出力の違いを確認できた
- [ ] `{{ $json.field }}` でデータをプロンプトに注入する仕組みを理解できた

> ✅ 全部チェックできたら完成です！おめでとうございます！

---

## トラブルシュート

| 症状 | 対処 |
|------|------|
| API エラー (401) | クレデンシャルの API Key を再確認 |
| モデルが見つからない | Model 名が `openai/gpt-4.1-mini` か確認 |
| レスポンスが空 | Chat Model がパネル下部で接続されているか確認 |
| データが注入されない | `fx` ボタンで Expression モードに切り替わっているか確認 |
| 実行が遅い | AI の処理中。10-30秒ほど待ってください |
| 「Source for Prompt」が見つからない | ノードバージョンを確認。最新版では上部に表示 |

---

## 完成！

おめでとうございます！サロン口コミ分析ワークフローが完成しました。

```
Manual Trigger → HTTP Request → HTML(Extract) → Edit Fields → Basic LLM Chain
                (ページ取得)    (データ抽出)      (整形)        (AI分析)
                                                                  ↑
                                                          OpenRouter Chat Model
```

> `slides/outro.md` のまとめに進みましょう。
