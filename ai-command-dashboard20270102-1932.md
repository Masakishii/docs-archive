# ai-command-dashboard 仕様書・機能一覧

- 版: 0.1.0
- コミット: d50f6b8
- 作成日: 2027-01-02 JST

# 4者AI 司令塔ダッシュボード（MVP・案B）

スマホ1画面で、4者（Cue・イロ・サキ・Gemini）の最新状況・受け渡し（inbox）・統合タイムラインを確認できる閲覧専用ビューアです。

- 方式: 案B（VPS上 Node.js サーバー、外部npm依存なし）
- 対象リポジトリ: 非公開 `Masakishii/ai-bridge`（環境変数で変更可能）
- 権限: 閲覧専用（`GET` / `HEAD` のみ、編集・削除・コミットAPIなし）
- 秘密情報: ソースコード・GitHubには一切含めず、起動後に `.env` または環境変数で投入

## 主な機能

1. **4者ステータスカード**
   - 確認ログ（`check-log.md`）と作業記録（`work-log/`・メモ）を分けて表示
   - ラベルは記録日時からの目安であり、AIの実際の稼働状態を示すものではありません。日付のみのメモは時刻不明と表示します。
2. **受け渡し（inbox）サマリー**
   - `handoff/inbox-{cue,muse,saki,gemini}/` 直下のファイルから `.gitkeep` / `README.md` を除外して集計（フォルダ内は含めません）
   - `check-log.md` の受領記載中のファイル名だけを照合し、`未確認（要照合）` / `受領済み` を目安として分類。確認ログがない場合は `確認状況不明` と表示します。古い形式や添付ファイルなどは自動判定できない場合があります。
3. **統合タイムライン**
   - GitHub最新コミット・作業記録・メモ・確認ログを日時降順（JST）で1本に表示
   - AI別・コミット別のフィルタチップ
   - タップでボトムシートのMarkdown簡易プレビュー表示＋GitHubリンク
4. **セキュリティ**
   - Basic認証（`BASIC_AUTH_USER` / `BASIC_AUTH_PASSWORD`）未設定時は `ALLOW_NO_AUTH=1` を明示しない限り起動ブロック（`503`）
   - デフォルト待受 `127.0.0.1:3020`（外部公開は Cloudflare Tunnel / リバースプロキシ前提）
   - `/api/file` は許可フォルダ配下の `.md` / `.txt` / `.json` のみ（パストラバーサル・隠しファイル拒否）
   - MarkdownプレビューはHTMLエスケープ後に限定変換し、`https://` / `http://` 以外のリンクを無効化
   - CSP / `X-Frame-Options: DENY` / `nosniff` / `Referrer-Policy: no-referrer` を付与

## ローカル / `aiwork` での起動・確認手順

```bash
# 1. クローン（作業場所は /home/aiwork/work/）
cd /home/aiwork/work
git clone https://github.com/Masakishii/ai-command-dashboard.git
cd ai-command-dashboard

# 2. ビルドチェック・テスト
npm run build
npm test

# 3. 非公開設定ファイルを作成（Git管理外）
cp .env.example .env
chmod 600 .env
# .env に以下を設定（実値はチャット・GitHubに置かない）
#   GITHUB_TOKEN=<ai-bridge の Contents: Read-only の Fine-grained PAT>
#   BASIC_AUTH_USER=<任意のユーザー名>
#   BASIC_AUTH_PASSWORD=<十分に長いパスワード>
#   HOST=127.0.0.1
#   PORT=3020
#   DEMO_MODE=0

# 4. 起動
npm start
```

### トークン投入前のデモ確認（任意）

```bash
ALLOW_NO_AUTH=1 DEMO_MODE=1 HOST=127.0.0.1 PORT=3020 npm start
```

### 応答確認コマンド

```bash
curl -s http://127.0.0.1:3020/health
# username を .env の BASIC_AUTH_USER に置き換える。パスワードは対話入力。
curl -i -u 'username' http://127.0.0.1:3020/api/dashboard
```

## 本番適用手順（オーナー作業用メモ）

本番フォルダへの配置・pm2登録・ポート/Tunnel公開はオーナー側で実施します。

```bash
# 1. 本番配置先にクローン（または更新）
git clone https://github.com/Masakishii/ai-command-dashboard.git
cd ai-command-dashboard
npm run build
npm test

# 2. .env を作成して権限 600 に設定（GITHUB_TOKEN / BASIC_AUTH_USER / BASIC_AUTH_PASSWORD 必須）
cp .env.example .env && chmod 600 .env
nano .env

# 3. ポートの空きを確認してからpm2登録（重複する場合は .env の PORT を変更）
ss -ltn | grep ':3020 ' || true
pm2 start src/server.mjs --name ai-command-dashboard --cwd "$(pwd)"
pm2 save

# 4. ヘルスチェック
curl -s http://127.0.0.1:3020/health

# 5. 公開設定（Cloudflare Tunnel または Nginx）
#    Cloudflare Tunnel の場合:
#      hostname: (任意のサブドメイン) -> service: http://127.0.0.1:3020
#    認証なしでの外部公開は行わないこと（Basic認証 + 可能なら Cloudflare Access の併用を推奨）。
```

## 必要な GitHub トークン権限

- 種類: Fine-grained Personal Access Token
- 対象リポジトリ: `Masakishii/ai-bridge` のみ
- 権限: Repository permissions → `Contents: Read-only`（コミット履歴とファイル参照に利用）
