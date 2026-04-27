---
marp: true
theme: default
paginate: true
header: "n8n 1時間ハンズオン"
---

# まとめ

---

## 今日作ったもの

```
Manual Trigger → HTTP Request → HTML(Extract) → Edit Fields → Basic LLM Chain
                (ページ取得)    (データ抽出)      (整形)        (AI分析)
                                                                  ↑
                                                          OpenRouter Chat Model
```

ホットペッパービューティーの口コミ（評価4.53、1851件）から AI 分析レポートを自動生成。

---

## 学んだこと

| 演習 | 学んだこと |
|------|-----------|
| 演習1 | ノード追加・接続・実行の基本操作 |
| 演習2 | HTTP Request でデータ取得、HTML パース、データ整形 |
| 演習3 | AI（LLM）によるデータ分析、プロンプトエンジニアリング |

**共通スキル:**
- n8n のデータモデル（JSON アイテムの配列）
- 式 `{{ $json.field }}` によるデータ参照

---

## 次のステップ

### このワークフローを発展させるなら

- **Schedule Trigger** に変えて毎週自動実行
- **Slack / メール通知** で分析結果を自動送信
- **複数サロン** の URL をループで処理して比較分析
- **Google Sheets** に結果を蓄積して推移を追跡

### n8n をもっと使いこなすなら

- **テンプレートギャラリー**: 他の人が作ったワークフローを参考にする
- **コミュニティ**: https://community.n8n.io/
- **公式ドキュメント**: https://docs.n8n.io/

---

## 参考リンク

| リソース | URL |
|----------|-----|
| n8n Cloud | https://app.n8n.cloud/ |
| n8n ドキュメント | https://docs.n8n.io/ |
| n8n テンプレート | https://n8n.io/workflows/ |
| n8n コミュニティ | https://community.n8n.io/ |
| OpenRouter | https://openrouter.ai/ |

---

## お疲れさまでした！

質問があればどうぞ。
