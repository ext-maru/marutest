# marutest — coaris ホールディングス 統括経理

coaris の経理MCPサーバー（全社の出納データ）に接続するためのセットアップ用リポジトリ。

## セットアップ（Claude Code on the web）

1. claude.ai/code のこのリポジトリの **環境設定（Environment settings）** を開く
2. **Network access** に `coaris-ai-accounting-mvp-3l2l.vercel.app` を許可ドメインとして追加（または Full access に設定）
3. **環境変数** に `COARIS_MCP_TOKEN` を追加し、値に連携コード（`agk_...`）を設定
4. 新しいセッションを開始すると、`.mcp.json` の設定により `coaris-accounting` MCPサーバーが自動接続される

トークンはリポジトリにコミットせず、必ず環境変数で渡すこと。
