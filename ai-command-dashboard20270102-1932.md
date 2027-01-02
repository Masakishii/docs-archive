# 4者AI 司令塔ダッシュボード（ai-command-dashboard）仕様書・機能一覧

- 版: 0.1.0（コミット `45a7c9e`）
- 作成日: 2027-01-02（JST）
- リポジトリ: https://github.com/Masakishii/ai-command-dashboard （public）
- 構成: 案B（VPS上 Node.js サーバー、外部npm依存ゼロ、閲覧専用、スマホ縦画面優先）

## 概要

非公開リポジトリ `Masakishii/ai-bridge` の状況（4者AI: Cue・イロ・サキ・Gemini の最新確認ログ、最新作業記録/メモ、受け渡し inbox、統合タイムライン）を、スマホ1画面で閲覧できる自分専用ダッシュボード。

## 主な機能

1. **4者ステータスカード**
   - 確認ログ（`check-log.md`）と作業記録（`work-log/`・日付付きメモ）を分離して表示
   - 状態ラベル: `稼働中` / `確認のみ` / `待機中` / `しばらく更新なし` / `未着手（一時休止）`
2. **受け渡し（inbox）サマリー**
   - `handoff/inbox-{cue,muse,saki,gemini}/` から `.gitkeep` / `README.md` を除外して集計
   - `check-log.md` の受領確認記載と照合し、`未確認` / `受領済み` を自動分類
3. **統合タイムライン**
   - GitHubコミット・作業記録・メモ・確認ログを JST 日時降順で統合
   - フィルタチップ（すべて / Cue / イロ / サキ / Gemini / コミット）
   - タップでボトムシートMarkdown簡易プレビュー＋GitHubリンク
4. **セキュリティ設計**
   - 閲覧専用（`GET` / `HEAD` のみ、書き込みAPIなし）
   - Basic認証（`BASIC_AUTH_USER` / `BASIC_AUTH_PASSWORD`）標準装備。未設定時は `ALLOW_NO_AUTH=1` を明示しない限り `503` で保護
   - GitHubトークン（`Contents: Read-only` 推奨）はソース・GitHubに含めず、起動後に `.env`（権限600）または環境変数で投入
   - `/api/file` は許可フォルダ配下の `.md` / `.txt` / `.json` のみ（パストラバーサル・隠しファイル拒否）
   - Markdown簡易表示はHTMLエスケープ後に限定変換し、`https://` / `http://` のみリンク許可
   - CSP / `X-Frame-Options: DENY` / `nosniff` / `Referrer-Policy: no-referrer` を付与
5. **運用・確認エンドポイント**
   - `GET /health`: `{ ok, app, version, commit, authEnabled, githubConfigured, demoMode, cacheAgeSec }`
   - `GET /api/dashboard[?refresh=1]`: TTLキャッシュ付き統合データ（既定120秒）
   - `GET /api/file?path=<relative>`: 許可テキストファイルのプレビュー

## ファイル構成

- `src/server.mjs`: HTTPサーバー・Basic認証・セキュリティヘッダ・APIルーティング
- `src/config.mjs`: 環境変数・`.env` ローダー
- `src/parser.mjs`: `check-log.md` 解析・inbox分類・状態判定・タイムライン統合
- `src/github.mjs`: GitHub REST API 読み取り専用クライアント・TTLキャッシュ
- `src/demo.mjs`: トークン未設定時のデモデータ（`DEMO_MODE=1` 時のみ）
- `public/index.html`, `public/styles.css`, `public/app.js`: スマホ優先UI
- `scripts/check.mjs`: 構文チェック・必須ファイル確認・秘密情報パターンチェック
- `tests/parser.test.mjs`, `tests/server.test.mjs`: 単体・結合テスト（計10件）
