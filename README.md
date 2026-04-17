# Bank of Technology v0.4

技術・発明の産業化評価と企業マッチングを行うWebアプリ。

## プロジェクト構成

```
/
├── server.js          # Expressサーバー + Anthropic APIプロキシ
├── package.json       # Node.jsプロジェクト設定
├── .env               # APIキー設定（gitignore対象）
├── .env.example       # APIキー設定サンプル
└── public/
    └── index.html     # フロントエンド（黒背景・ゴールドデザイン）
```

## 機能

- 技術・発明テキストの入力
- 評価対象企業の追加（最大4社）
- Mock / AI モード切替
- 評価指標（技術隣接性・ノウハウ・暗黙知・産業化ポテンシャル）
- 企業マッチングスコアと詳細表示
- Anthropic APIプロキシ（`POST /api/evaluate`）

## セットアップ

```bash
npm install
```

`.env` を作成してAPIキーを設定：

```
ANTHROPIC_API_KEY=sk-ant-xxxxxxxx
```

## 起動

```bash
npm start
# http://localhost:3000
```

## APIキーの取得

1. https://console.anthropic.com → API Keys
2. 新しいキーを発行
3. Plans & Billing でクレジットを追加（最小$5）
4. `.env` に設定

## 次回やること

- [ ] UIをBoT v0.5にリファイン（レスポンシブ改善、ダッシュボード追加）
- [ ] 評価結果のPDFエクスポート機能
- [ ] 複数セッションの履歴保存
