# Discord VC Auto-Kick Bot

寝落ち検知・自動キック機能を持つDiscord VCボットです。

## 機能

- **自動キック機能**: 一定時間無音のユーザーを自動的にVCからキック
- **作業モード**: 長時間の作業用に警告付きの延長タイマー
- **柔軟な設定**: サーバーごとにタイムアウト時間やログチャンネルを個別設定
- **ログ機能**: キック履歴やBot動作のログを記録

## 動作仕様

### 通常モード（デフォルト）
- 参加後30分無音でキック

### 作業モード（`/vc work`実行後）
- 60分無音 → DM警告
- 90分無音 → 警告音再生
- 120分無音 → 自動キック

### キックされない条件
- VCに1人だけの場合
- 参加から15分以内（猶予期間）
- 定期的に音声アクティビティがある
- ミュート解除などの操作を行った

## Botの招待

共通の招待リンクはありません。自分のアプリを作り、そのIDの招待リンクを作ります。

1. [Discord Developer Portal](https://discord.com/developers/applications) の「New Application」でアプリを作る
2. 「OAuth2」の「URL Generator」で、Scopes の `bot` と `applications.commands` を選ぶ
3. Bot Permissions で下の「必要な権限」を選ぶ
4. 生成されたURLを開き、Botをサーバーに追加する

トークンやIntentの設定は [SETUP_GUIDE.md](SETUP_GUIDE.md) を参照してください。

### 必要な権限

- View Channels（チャンネルを見る）
- Send Messages（メッセージを送信）
- Embed Links（埋め込みリンク）
- Connect（接続）
- Move Members（メンバーを移動）
- Manage Roles（ロールの管理。`/vc work` で「作業中」ロールを付け外しするため）
- Use Voice Activity（音声検出を使用）

## 使用方法

### 基本コマンド

| コマンド | 説明 |
|---------|------|
| `/vc work` | 作業モードの切り替え（もう一度実行すると通常モードに戻る） |
| `/vc status` | 現在の監視状態とタイムアウト時間を表示 |

### 管理者コマンド

| コマンド | 説明 |
|---------|------|
| `/vc enable` | VC監視を有効化 |
| `/vc disable` | VC監視を無効化 |
| `/vc timeout [normal] [work]` | タイムアウト時間を設定（分単位） |
| `/vc setlog <チャンネル>` | ログチャンネルを設定 |

作業モードのDM警告は、`work` に設定した時間の半分が過ぎた時点で届きます。

## 設定例

```bash
# 通常モードを45分に設定
/vc timeout normal:45

# 作業モードを3時間に設定
/vc timeout work:180
```

## サポート

問題や要望がある場合は、以下にお問い合わせください：

- [GitHub Issues](https://github.com/torifo/discord-vc-watcher-bot/issues)

## ライセンス

[MIT](LICENSE) © 2025–2026 torifo

## 更新履歴

### v1.0.0
- 基本的な自動キック機能
- 作業モード実装
- スラッシュコマンド対応
- サーバー別設定機能
