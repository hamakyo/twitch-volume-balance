# プライバシーポリシー — Volume Balance for Twitch

最終更新日: 2026-12-13

本プライバシーポリシーは、Chrome 拡張機能「Volume Balance for Twitch」（リポジトリ: `hamakyo/twitch-volume-balance`、以下「本拡張機能」）におけるデータの取り扱いについて説明します。

## 1. 保存するデータと保存先

本拡張機能は、音量補正機能を動作させるために必要な最小限の設定データのみを Chrome のストレージ機能（`chrome.storage.sync` および移行時のみ `chrome.storage.local`）に保存します。

- **チャンネル別の音量補正値 (`gains`)**: Twitch のチャンネル名（小文字英数字・アンダースコア、最大 150 件）またはアーカイブで配信者を検出できない場合の動画識別子（`vod_<動画ID>`）と、それに対応する音量補正倍率（0〜200%）
- **有効・無効状態 (`enabled`)**: 本拡張機能の音量補正が有効かどうかの設定
- **移行状態 (`migrationVersion`)**: 旧バージョンの `chrome.storage.local` から `chrome.storage.sync` への自動移行が完了しているかを示す内部フラグ

Chrome Sync が有効になっている場合、これらの設定はユーザー自身の Google アカウントに紐づく Chrome ブラウザ間でのみ Google の同期機能を通じて同期されます。開発者が同期データへアクセスすることはありません。

## 2. 収集・送信しないデータ

本拡張機能は、以下の行為を一切行いません。

- 個人情報（氏名、メールアドレス、アカウント情報等）の収集・保存
- 開発者のサーバーや第三者サーバーへのデータ送信（ネットワーク通信機能を含みません）
- 視聴履歴・閲覧履歴の収集および外部送信
- アクセス解析、テレメトリ、広告配信、トラッキング
- データの販売、貸与、第三者への共有・提供
- 音声データの録音、保存、外部送信（Web Audio API による音量補正および出力レベル計測は、すべてユーザーのブラウザ内メモリ上のみで完結します）

## 3. 動作対象サイト

本拡張機能のコンテンツスクリプトは、以下の Twitch ドメイン上でのみ動作します。

- `https://www.twitch.tv/*`
- `https://m.twitch.tv/*`
- `https://player.twitch.tv/*`

上記以外のウェブサイトではスクリプトは実行されず、ページ内容へのアクセスも行いません。

## 4. 設定の書き出し・読み込み（JSON）

オプション画面（「保存済み一覧」）の「書き出し」「読み込み」機能は、ユーザーの明示的な操作により、ローカル端末とブラウザ間で JSON ファイルを保存・読み込む処理のみを行います。外部サーバーへファイルが送信されることはありません。

## 5. データの削除方法

保存された設定は、ユーザー自身の操作でいつでも削除できます。

- **現在開いているチャンネルのみ削除**: ツールバーのポップアップから「リセット」を押す
- **特定のチャンネルまたは全件を削除**: オプション画面（「保存済み一覧」）から個別の「削除」または「すべて削除」を押す
- **すべてのデータを一括削除**: Chrome の拡張機能管理画面（`chrome://extensions`）から本拡張機能をアンインストールする

## 6. ポリシーの変更

本プライバシーポリシーの内容は、機能追加や仕様変更に応じて改定することがあります。重要な変更がある場合は、本ページを更新してお知らせします。

## 7. お問い合わせ

本拡張機能およびプライバシーに関するお問い合わせは、以下の GitHub Issues よりご連絡ください。

- https://github.com/hamakyo/twitch-volume-balance/issues

---

## Privacy Policy Summary (English)

**Last updated:** 2026-12-13

**Volume Balance for Twitch** stores only minimal extension settings inside Chrome's built-in storage (`chrome.storage.sync`, plus a one-time read from `chrome.storage.local` to migrate legacy settings): per-channel volume gain values (up to 150 entries, including `vod_<videoId>` fallback keys when a streamer cannot be detected on a VOD), the global enabled/disabled flag, and a local migration version number.

- **No data collection or external transmission:** This extension does not collect personal information, does not send any data to developer or third-party servers, uses no analytics or tracking, and never sells or shares user data. All audio gain processing and output metering happen locally in the browser via the Web Audio API.
- **Scoped hosts:** Content scripts run only on `https://www.twitch.tv/*`, `https://m.twitch.tv/*`, and `https://player.twitch.tv/*`.
- **User control & deletion:** You can reset the current channel from the popup, delete individual or all saved entries from the Options page, export/import settings locally as JSON, or uninstall the extension to remove all stored data.
- **Contact:** Please open an issue at https://github.com/hamakyo/twitch-volume-balance/issues.
