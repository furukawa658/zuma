[![VS Marketplace](https://vsmarketplacebadges.dev/version/ShunsukeF.shintoghi.svg)](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.shintoghi)
[![VS Codeへインストール](https://img.shields.io/badge/install-VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.shintoghi)
[![License: MIT](https://img.shields.io/github/license/furukawa658/zuma)](https://github.com/furukawa658/zuma/blob/main/LICENSE)

![ContextTrimが137,000文字のログを必要な診断結果とGit diffへまとめる様子](https://raw.githubusercontent.com/furukawa658/zuma/main/vscode-extension/media/context-to-fix.gif)

ContextTrimは、大量のビルドログやテストログを、次の修正に必要な場所とGit diffへまとめる。

> **新規導入:** `ShunsukeF.shintoghi`をインストールする。ContextTrimはAgent Guardians内でShintoghi、Hyogi、THINK-X-RAYと一緒に保守される。単独版`ShunsukeF.inazuma-pwsh`はMarketplaceで掲載終了済みで、既存インストールの互換IDだけを維持する。`inazumaPwsh.*`設定と`contexttrim_*`ツール名は変更しない。

# ContextTrim - AI向けコンテキスト・ログ圧縮

[English README](https://github.com/furukawa658/zuma/blob/main/vscode-extension/README.md)

**巨大なログ、広すぎるファイル読込、繰り返しの失敗にAIコーディングエージェントのコンテキストを消費させない。**

ContextTrimは、CopilotとClaude Codeが必要な失敗情報だけに集中できるようにする。137,000文字の実測ログでは、原因候補の実装シンボルと該当するGit diffを含む約1%の応答を返す。同じコマンド、失敗、diffが繰り返された場合は、サーキットブレーカーで停止できる。

- **大きな診断結果を圧縮:** ビルドやテストのログ全体を再送せず、処理可能な大きさの結果を返す。
- **必要なコードだけを読む:** アウトライン、特定シンボル、行範囲、該当するGit diffだけを確認する。
- **修正ループを止める:** 変わらない失敗とdiffの繰り返しを検出し、それ以上の試行を止める。
- **ローカルで実行:** Rustを主軸とするコアはContextTrim運営の外部サービスを使わない。PowerShellはシェル機能だけで必要になる。
- **既存のAIエージェントと接続:** VS CodeではCopilot Chatへ自動登録し、Claude Codeへも実行ファイルを登録できる。

[VS Code Marketplaceからインストール](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.shintoghi) | [GitHubリポジトリ](https://github.com/furukawa658/zuma) | [変更履歴](https://github.com/furukawa658/zuma/blob/main/CHANGELOG.md)

## ContextTrimが役立つ場面

| ContextTrimなし | ContextTrimあり |
| --- | --- |
| 失敗のたびにビルドログやテストログを全件読む | グループ化したエラー、原因候補のシンボル、限定したソース、該当Git diffを受け取る |
| コマンド、失敗、diffが変わらないのに同じ処理を繰り返す | 実行ゲートで停止し、影響テストまたは狭い検証へ切り替える |
| 文脈を取り戻すためにファイル全体や以前の会話を再度読む | 必要な章や証跡だけを読み、次のチャットへ限定した引き継ぎを渡す |
| 実装、テスト、ログの詳細を次のプロンプトへ詰め込む | 作業上の事実と検証結果をローカルの検索可能な記録として残す |

.NETやTypeScriptのビルド修正、Playwrightやpytestの失敗絞り込み、変更シンボルの確認、長い作業の新しいチャットへの引き継ぎに使う。

## コンテキスト削減の実測値

次の値は、返却応答の文字数と元データの文字数を比較した結果である。チャット全体のトークン数や請求額の比較ではない。

| シナリオ | 元データ | ContextTrimの応答 | 割合 |
| --- | ---: | --- | ---: |
| 137,000文字の実行ログ | 137,000文字 | `summarize_log` | **1%**（約1,370文字） |
| 1行追記したログの差分取得 | 137,000文字以上 | `query_capsule` | **0.125%** |
| 68,000文字のMarkdown設計書 | 68,000文字 | `peek_file` | **7%**（約4,760文字） |
| 300 KBのチャット引き継ぎ | 300 KB | `contexttrim_handoff` | **2%未満**（上限6,000文字） |

## クイックスタート

### VS CodeとCopilot Chat

```text
ext install ShunsukeF.shintoghi
```

1. ワークスペースを信頼し、MCPサーバーを起動してツール呼び出しを許可する。
2. コマンドパレットから **ContextTrim: Setup Agent Instructions** を実行する。
3. 通常どおりビルドやテストを依頼する。構造化された失敗結果には `diagnosticContext`、`code`、`gitDiff` を含められる。

拡張機能は、対象プラットフォームの実行ファイル、MCPプロバイダー、PowerShellワーカーを自動登録する。`mcp.json` の手動設定は不要である。

### Claude Code

1. [GitHub Releases](https://github.com/furukawa658/zuma/releases)から対象プラットフォームのVSIXを取得して展開する。
2. `server/<runtime>/` 配下のファイルを一式まとめたままにする。
3. `claude mcp add contexttrim -- /absolute/path/to/InazumaPwsh` で実行ファイルを登録する。Windowsでは `InazumaPwsh.exe` を指定する。
4. **ContextTrim: Setup Agent Instructions** のルーティングルールを `CLAUDE.md` へ追加する。

PowerShell 7は任意である。`contexttrim_shell` だけが必要とし、ファイル読み取り、診断、その他のツールは `pwsh` なしで動作する。

## ContextTrimを選ぶべき理由

- **失敗原因候補から修正を始める:** エージェントに失敗経路全体を読ませず、原因候補の実装シンボルと該当するGit diffを返す。
- **必要な範囲だけを確認する:** アウトライン、シンボル、行範囲、まとまったエラー、証跡カプセルだけを読む。
- **同じ読み直しを省く:** ファイルやログに変更がなければ、再読込へ軽量な重複マーカーを返す。
- **繰り返しの失敗を遮断する:** 同じコマンド、失敗、Git diffが繰り返されたときにサーキットブレーカーを作動させる。
- **影響範囲の検査だけを実行する:** 関連テストを選び、新たなコンパイル、lint、ビルド、テストの問題だけを返す。
- **必要なシェル状態を保持する:** 専用セッション内でPowerShellの変数、モジュール、カレントディレクトリを再利用する。
- **次のチャットへ必要な情報だけを渡す:** 目的、Git状態、検証結果、次の行動をまとめ、過去の会話全体を再送しない。

![コンテキスト削減の前後比較](https://raw.githubusercontent.com/furukawa658/zuma/main/vscode-extension/media/before-after.gif)

## 主な機能

ContextTrimは7つの目的別ルーターを提供する。

- `contexttrim_task`: 目的、対象、受入条件、許可パスを登録する。
- `contexttrim_shell`: 永続PowerShellセッションを利用する。
- `contexttrim_verify`: ビルド、テスト、lint、型検査、影響テストを実行する。
- `contexttrim_read`: ファイル、シンボル、ログ、Playwrightトレースを絞って読む。
- `contexttrim_evidence`: 証跡、セマンティックGit diff、作業記憶、読取計画を扱う。
- `contexttrim_guard`: 実行ループ防止と出力予算を管理する。
- `contexttrim_handoff`: 次のチャットへ限定した引き継ぎを作る。

詳細なツール仕様、設定、セッション制限は[English README](https://github.com/furukawa658/zuma/blob/main/vscode-extension/README.md)と[docs/reference.md](https://github.com/furukawa658/zuma/blob/main/docs/reference.md)を参照する。

## 動作要件

- VS Code 1.101以降。Windows x64を検証済みで、Linux x64/arm64、macOS x64/arm64は実験的対応である。
- PowerShell 7は`contexttrim_shell`を使う場合だけ必要である。未導入時は非シェル機能を引き続き利用できる。
- .NET SDK、Playwright、Bun、pytest、Vitestを診断対象にする場合は、それぞれのツールチェーンをローカルへ導入する。
- 信頼済みワークスペースで利用する。VS Codeのローカル拡張ホスト内で動作し、リモート側のシェルやファイルシステムへ切り替えない。

## 最近の主な更新

- **2.0.0:** 公開名称をContextTrimへ変更し、7つの公開ツール名を目的が伝わる名称へ変えた。
- **1.3.x:** PowerShellなしで動くRustコア、予測的な影響コンテキスト、比較GIF、Marketplace向けの計測値中心の説明を追加した。
- **1.2.x:** ワークスペース単位の引き継ぎ、失敗診断、エージェント指示のセットアップ、ループ遮断通知を追加した。

全履歴は[CHANGELOG.md](https://github.com/furukawa658/zuma/blob/main/CHANGELOG.md)にある。

## 関連拡張機能

| 目的 | 拡張機能 | 役割 |
| --- | --- | --- |
| 会話をまたいで知見を思い出す | [Kioku](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.kioku-search) | 過去のタスクから学んだ内容を保存・検索する。 |
| 予算内で夜間処理を再開する | [Eien](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.eien) | 停止した作業を再開し、設定した上限で止める。 |
| 次のチャットへ渡す | [Tsugi](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.tsugi) | 検証済みの引き継ぎプロンプトを作る。 |
| 作業手順をSkill化する | [Waza](https://marketplace.visualstudio.com/items?itemName=ShunsukeF.waza) | 完了した作業を再利用可能なAgent Skillへまとめる。 |

## 互換性と注意事項

- ContextTrimの旧名称はZuma、さらに以前はInazumaPwshである。Marketplaceの拡張ID `ShunsukeF.shintoghi`、設定キー `inazumaPwsh.*`、環境変数、実行ファイル名、ログフォルダーは既存インストールの更新を続けるため従来名を維持する。
- LinuxとmacOSは実験的対応である。Job Objectがないため、サーバープロセスの異常終了時にワーカーが残る可能性がある。
- スクリプトは現在のユーザー権限で動作する。ContextTrimはセキュリティサンドボックスではない。信頼したクライアントだけを接続し、資格情報をスクリプトへ含めない。
- 完全なログは `%TEMP%/inazuma-pwsh-logs/` にUTF-8で保存する。3日を超えたログ、または合計200 MBを超えたログは起動時に削除する。ログには機密出力が含まれる可能性がある。

## ライセンス

MIT License © 2026 [Shunsuke F](https://github.com/furukawa658)。詳細は `LICENSE` と `THIRD-PARTY-NOTICES.txt` を参照する。
