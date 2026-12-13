# Chrome Web Store 提出ガイド（Volume Balance for Twitch）

Chrome Web Store Developer Dashboard への入力内容と提出手順をまとめたドキュメントです。各欄の文面はそのままコピーして利用できます。

---

## 1. ストア掲載情報（Store listing）

### 拡張機能名（Name）

```text
Volume Balance for Twitch
```

> 商標審査対策として、公式製品と誤認されない `"<機能名> for Twitch"` 形式にしています（`manifest.json` の `name`・`action.default_title` と一致）。

### 概要（Summary / 132 文字以内）

**日本語（81 文字）:**

```text
配信者ごとの音量差を記憶し、Twitch の再生音量をチャンネル別に自動補正します。配信・アーカイブの両方に対応し、Chrome Sync で端末間同期できます。
```

**英語（120 文字・英語ロケールを追加する場合）:**

```text
Remember per-channel volume adjustments on Twitch streams and VODs, with real-time metering, shortcuts, and Chrome Sync.
```

### 詳細説明文（Description）

**日本語:**

```text
Twitch で配信者を変えたときに「声が小さすぎる」「音量が大きすぎる」と感じる手間を減らすための Chrome 拡張機能です。
チャンネルごとに 0〜200% の音量補正値を記憶し、別の配信へ移動しても自動で最適な音量へ切り替えます。

■ 主な機能
・チャンネルごとに 0〜200% の音量補正を自動保存・自動適用
・75% / 100% / 125% / 150% のプリセットと直感的なスライダー
・100% を超える増幅は Web Audio API で処理し、急なピークを抑えるリミッターを搭載
・補正中の出力レベルをリアルタイムメーターで確認可能
・ライブ配信だけでなく、twitch.tv/videos/ 形式のアーカイブ（VOD）でも配信者を自動検出して同じ設定を適用（配信者を検出できない場合はアーカイブ専用設定に自動フォールバック）
・キーボードショートカット対応（Alt+Shift+↑ / ↓ / 0 / M、macOS は Command+Shift+...）
・Chrome Sync による端末間の設定同期（最大 150 チャンネル）
・保存済みチャンネル一覧の管理と JSON 形式でのバックアップ書き出し・読み込み

■ プライバシーと最小権限設計
・Twitch（www.twitch.tv / m.twitch.tv / player.twitch.tv）上でのみ動作し、他のサイトにはアクセスしません
・設定データは Chrome ストレージ内にのみ保存され、外部サーバーへの送信・収集・解析は一切行いません

■ ご注意
・Twitch 自体の音量スライダーは基準音量としてそのまま併用できます。100% を超える増幅で音割れする場合は、Twitch 側の音量を少し下げてから補正してください。
・他の音声加工系拡張機能が同じ動画要素に Web Audio API を接続している場合、併用できないことがあります。
・本拡張機能は非公式の独立したツールであり、Twitch Interactive, Inc. とは一切関係ありません。
```

**英語短文（必要に応じて併記）:**

```text
Volume Balance for Twitch remembers per-channel volume adjustments (0–200%) across Twitch live streams and VOD archives. It uses the Web Audio API with a built-in limiter for boosting quiet streams, shows a real-time output level meter, supports keyboard shortcuts, syncs settings via Chrome Sync, and runs strictly on Twitch domains with zero external data collection.

This is an unofficial extension and is not affiliated with Twitch Interactive, Inc.
```

### 推奨カテゴリ・言語設定

| 項目 | 推奨設定 | 備考 |
| --- | --- | --- |
| カテゴリ | **ツール（Tools）** | または **エンターテイメント（Entertainment）**（メディア再生補助） |
| 主要言語 | **日本語** | UI・説明文ともに日本語ベース |

### ストア素材（Graphic assets）

| 素材 | パス | 仕様 |
| --- | --- | --- |
| ストアアイコン（128×128） | `assets/icon-128.png` | PNG 128×128 |
| スクリーンショット 1 | `store/screenshots/01-popup.png` | 1280×800・24-bit RGB PNG（透過なし） |
| スクリーンショット 2 | `store/screenshots/02-options.png` | 1280×800・24-bit RGB PNG（透過なし） |
| スクリーンショット 3 | `store/screenshots/03-shortcuts.png` | 1280×800・24-bit RGB PNG（透過なし） |

---

## 2. プライバシー慣行タブ（Privacy practices）

### 単一目的の説明（Single purpose description）

**日本語:**

```text
Twitch の配信およびアーカイブ動画において、チャンネルごとの音量補正値（0〜200%）を保存・自動適用し、配信者ごとの音量差を均一化することのみを目的としています。
```

**英語（審査担当者向け併記用）:**

```text
The single purpose of this extension is to save and automatically apply per-channel volume gain adjustments (0–200%) for Twitch live streams and VOD archives so users can maintain a consistent listening volume across streamers.
```

### 権限の理由（Permission justification）

#### `storage` 権限

**日本語:**

```text
チャンネルごとの音量補正値（最大150件）、拡張機能の有効・無効状態、および旧バージョンのローカル設定からの移行フラグを chrome.storage.sync に保存し、ユーザーの Chrome 間で同期するために使用します。初回起動時の移行処理のみ chrome.storage.local を参照します。
```

**英語:**

```text
Used to save per-channel volume gain values (up to 150 channels), the enabled/disabled toggle state, and a one-time migration flag in chrome.storage.sync so settings sync across the user's Chrome browsers. chrome.storage.local is read only once during initial migration from older versions.
```

#### ホスト権限（`https://www.twitch.tv/*`, `https://m.twitch.tv/*`, `https://player.twitch.tv/*`）

> `manifest.json` の `content_scripts.matches` として上記 3 ドメインのみを対象にしています。

**日本語:**

```text
Twitch の配信ページ・モバイルページ・埋め込みプレイヤー上の <video> 要素へ Web Audio API（GainNode / DynamicsCompressorNode / AnalyserNode）を接続して音量補正と出力レベル計測を行い、URL およびアーカイブページの DOM / 構造化データから配信者名を検出するために必要です。Twitch 以外のドメインでは一切動作しません。
```

**英語:**

```text
Required to run content scripts exclusively on Twitch web, mobile, and embedded player pages in order to attach Web Audio API gain/limiter/analyser nodes to <video> elements and identify the current streamer from the Twitch URL or archive page metadata. The extension does not run on any other websites.
```

#### リモートコードの使用（Are you using remote code?）

- 選択: **いいえ、リモートでホストされているコードは使用していません（No, I am not using Remote code）**
- 補足: すべての JavaScript / HTML / CSS は拡張機能パッケージ内に静的に同梱されており、外部スクリプトの読み込みや `eval` 等は一切行っていません。

### データ使用の申告（Data usage）

- **ユーザーデータの収集**: すべての項目を **未選択（データ収集なし）** にします。
- **認定チェックボックス（Limited Use ポリシー準拠）**: 以下 3 項目にチェックを入れます。
  - [x] 承認された使用事例以外で、ユーザーデータを第三者に販売または転送することはありません
  - [x] アイテムの主な機能に関係のない目的で、ユーザーデータを使用または転送することはありません
  - [x] 信用度を判断するため、または融資目的で、ユーザーデータを使用または転送することはありません

### プライバシーポリシー URL

```text
https://github.com/hamakyo/twitch-volume-balance/blob/main/PRIVACY.md
```

> ※ 審査時に公開アクセス可能である必要があるため、対象リポジトリが Public であることを確認してください（Private リポジトリのまま提出すると審査側が `PRIVACY.md` を閲覧できず却下されます）。

---

## 3. 提出チェックリスト

1. **提出用 ZIP の生成と確認**
   - [ ] `npm run package` を実行し、`release/twitch-volume-balance-v<version>.zip` がエラーなく生成されることを確認する
   - [ ] ZIP 内に `manifest.json`・`background.js`・`assets/`・`content/`・`lib/`・`options/`・`popup/` のみが含まれ、`PRIVACY.md`・`docs/`・`store/`・`tests/` が混入していないことを確認する
2. **デベロッパー登録（初回のみ）**
   - [ ] [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole) に登録し、デベロッパー連絡先メールアドレスの認証を完了する
3. **パッケージのアップロード**
   - [ ] 新しいアイテムを作成し、`release/twitch-volume-balance-v<version>.zip` をアップロードする
4. **ストア掲載情報・素材の登録**
   - [ ] 概要・詳細説明文・カテゴリ・主要言語を入力する
   - [ ] ストアアイコン（`assets/icon-128.png`）を登録する
   - [ ] スクリーンショット（`store/screenshots/01-popup.png`〜`03-shortcuts.png`、1280×800・透過なし）をアップロードする
5. **プライバシー慣行の入力**
   - [ ] 単一目的、`storage` / ホスト権限の理由、リモートコード不使用を記入する
   - [ ] データ収集なし・Limited Use 認定のチェックを入れる
   - [ ] プライバシーポリシー URL（`https://github.com/hamakyo/twitch-volume-balance/blob/main/PRIVACY.md`）を設定し、ブラウザのシークレットウィンドウで開けることを確認する
6. **公開範囲の選択と提出**
   - [ ] 公開設定（**一般公開** または **限定公開**）を選択する
   - [ ] 「審査のために送信」を実行する
