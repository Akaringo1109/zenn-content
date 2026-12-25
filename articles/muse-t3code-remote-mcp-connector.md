---
title: "Muse と T3 Code をリモート MCP でつなぎ会話でエージェントを動かす"
emoji: "🔌"
type: "tech"
topics: ["muse", "t3code", "mcp", "aiagent", "meta"]
published: true
published_at: 2026-12-25 09:00
publication_name: "trellis"
---

Meta のパーソナル AI エージェント「Muse」と、複数の AI コーディングエージェントを束ねる「T3 Code」を、T3 Connect のリモート MCP でつなぎました。

チャットやスマホの音声通話から T3 Code のスレッドを読み取り、指示を送り、完了（Done）検知で要約を受け取るまでの最小手順と実機検証の記録です。

![ユーザー端末の Muse、Meta Cloud、T3 Connect リレー、ローカル PC 上の T3 Code を結ぶシステム構成図と、音声・チャット指示から Done 検知・要約返答までの往復ループ概念図のハイブリッド図解](/images/muse-t3code-remote-mcp-connector/99196c9f3d8bc498.png)

*システム構成と会話往復ループの全体像。クラウドの Muse から T3 Connect リレー経由で手元 PC の T3 Code を直接操作する*

T3 Code の初期導入や T3 Connect 自体の有効化手順は扱いません。
福岡で AI による業務改善や自動化、Web 制作などに取り組んでいる Trellis です。

:::message
2026 年 12 月 23 日夜に、Windows 11 上の T3 Code（`0.1.17`）・Windows 版 Muse アプリ・Android スマホ（Firefox・Muse アプリ）で検証した記録です。
手元の PC と T3 Code が起動していることが前提で、アプリの更新により画面や挙動は変わる可能性があります。
:::

## 会話と音声で T3 Code 自体を操作したい

T3 Code（[公式サイト](https://t3.codes)）は、Claude Code や Antigravity といった複数の AI エージェントを 1 つの画面で並列に動かせるツールです。

https://zenn.dev/trellis/articles/t3code-herdr-mobile-agents

並列に動くスレッドが増えるほど、返ってきた長いテキストを目で追って状況を把握し、次の指示を打つ負担が大きくなります。

前回の記事では、Meta のパーソナル AI エージェント「Muse」（[公式紹介](https://ai.meta.com/muse)）の通話機能と画面操作機能の Computer Use を組み合わせ、画面を読み上げて要約してもらう試みを書きました。

https://zenn.dev/trellis/articles/muse-computer-use-t3code-voice

ただ、画面操作ベースだとウィンドウの状態や表示中の 1 スレッドに縛られる場面が残ります。
そこで今回は、画面越しではなく **T3 Connect のリモート MCP（Model Context Protocol）を経由して Muse と T3 Code 自体をつなぐ** 構成を試しました。

## リモート MCP でつなぐ全体構成

T3 Code のリモート接続機能「T3 Connect」を有効にすると、外部クライアントと通信するための公開 HTTPS リレー（MCP エンドポイント）が発行されます。

クラウド側で動く Muse にこのエンドポイントをカスタムコネクタとして登録すると、冒頭の構成図のように、クラウドの Muse ⇔ T3 Connect リレー ⇔ 稼働中の手元 PC 上の T3 Code という経路でつながります。

画面の見た目に頼らず MCP ツールを直接呼べるため、裏側で動く複数スレッドの一覧取得や要約、会話の流れでの指示送信、完了（Done）検知までを Muse との対話だけで回せます。

## Muse に T3 Connect のリモート MCP をつなぐ手順

### 1\. T3 Connect の公開 MCP URL を確認する

すでにスマホ連携用などで T3 Connect を有効にしている場合、T3 Code 側での追加設定は不要です。
設定画面（`Settings` → `Connections`、または Web 版の `app.t3.codes`）から公開 MCP URL を控えます。

```text
https://<環境ごとのリレーホスト名>.t3coderelay.com/mcp
```

ローカル専用の `http://127.0.0.1:3773` はクラウド側の Muse から届かないため、必ず `https://` で始まる T3 Connect の URL を使います。

### 2\. チャットからカスタムコネクタ作成を依頼する

今回の環境では、Muse アプリの `設定` → `コネクター` を確認した限り、`利用可能` にも `リンク済み` にもカスタムコネクタの追加ボタンが見当たりませんでした。

![Muse アプリの「設定」→「コネクター」画面。公式連携の一覧はあるが、カスタムコネクタ追加ボタンは見当たらない](/images/muse-t3code-remote-mcp-connector/6d7fe025a61185a2.png)

*Muse の「コネクター」画面。設定画面に手動追加ボタンが見当たらなかったため、チャットから依頼した*

そこで Muse のチャットから、Streamable HTTP 方式のカスタムコネクタ作成を次のプロンプトで依頼しました。

```text
リモート MCP サーバーのカスタムコネクタ（Custom Connector）を作成して接続してください。

- 名前: T3 Code
- URL: https://<環境ごとのリレーホスト名>.t3coderelay.com/mcp
- 方式: リモート MCP サーバー（Streamable HTTP / OAuth）

OAuth 認証が必要なら認証リンクやボタンを出してください。
```

送信すると Muse が OAuth メタデータと必要スコープ（`orchestration:read` と `orchestration:operate`）を自動確認し、チャット内に `T3 Code コネクター` の連携カードを表示します。

![Muse が OAuth メタデータを自動検出し、チャット内に「T3 Code コネクター」の連携カードを表示した画面](/images/muse-t3code-remote-mcp-connector/bca37b610430d42d.png)

*OAuth メタデータの確認後にチャット内へ連携カードが表示された*

### 3\. OAuth 認可とドメイン許可を通す

カード内の「連携する」を押すと、Muse アプリ内に確認モーダルが開きます。

![Muse アプリ内に表示された「T3 Code カスタムコネクター」の確認モーダル](/images/muse-t3code-remote-mcp-connector/2cf4aeb740a4cb0b.png)

*確認モーダルの青い「連携する」を押すと、T3 Connect の OAuth 認可ページへ進む*

ブラウザで `app.t3.codes/approve-agent` が開きます。
コールバック先はクラウド側（`https://agent.meta.ai/api/hatch/oauth/callback`）のため、サインイン済みのスマホブラウザから開いて承認しました。

T3 Connect 側の認可画面では、エージェントに与える実行権限を 5 段階から選べます。

- `Read only`: プロジェクトやスレッドの読み取りのみ（起動や送信は不可）
- `Supervised`: コマンド実行やファイル変更のたびに確認
- `Auto-accept edits`: 編集は自動許可し、その他の操作は確認
- `Auto`: 対応プロバイダの定常操作は自動許可し、それ以外は確認
- `Full access`: 確認なしでコマンド実行や編集を許可

今回は読み取りと指示送信の両方を試すため `Auto` を選びました。

![スマホブラウザで開いた T3 Connect の「Connect Muse」認可画面。権限に Auto を選択して承認している状態](/images/muse-t3code-remote-mcp-connector/0b985dc04d9247cf.png)

*スマホ側の T3 Connect 認可画面。権限レベルを選んで承認すると、コールバック経由で Muse 側へ完了が返る*

OAuth 認可が終わると、今度は Muse のチャットに「`Museにt3coderelay.comとの情報共有を許可しますか？`」という確認カードが出ます。

ここで「**このサイトで常に許可**」を選ぶと、Muse からリレードメインへ通信する際の確認カードが出なくなります（T3 Code 側の実行権限は、上の OAuth 認可で選んだ設定に従います）。

![OAuth 認可後に Muse のチャットへ表示されたドメイン情報共有の確認カード。「このサイトで常に許可」を赤枠で示した画面](/images/muse-t3code-remote-mcp-connector/7217c06067aed374.png)

*Muse 側のドメイン情報共有の許可カード。T3 側の実行権限とは別レイヤーの確認になる*

### 4\. 接続完了とリンク済み状態を確認する

ドメインを許可すると、Muse は `list-tools`（MCP の `tools/list` に相当）と `orchestrator_capabilities` を実行し、接続完了を返してきました。

T3 Code 側では 67 ツールが見えており、Muse 自身の報告上ではプロジェクト削除や PR マージ等を外した中核 20 ツール（一覧・読み取り・検索・待機・作成・送信・整理・モデル設定）を許可リストに絞った旨が表示されました（技術的な制限か運用ルールかは画面からは判別できません）。

![Muse から返ってきた T3 Code 接続完了の報告画面。ツール検出と運用リストへの絞り込みが記載されている](/images/muse-t3code-remote-mcp-connector/4bdcd7fe4604ef9f.png)

*接続完了時の報告。ツール一覧とプロバイダ情報の取得まで自動で通った*

完了後に `設定` → `コネクター` → `リンク済み` を開くと、`T3 Code（カスタム）` が追加されています。

![設定完了後の「設定」→「コネクター」→「リンク済み」画面。一覧に「T3 Code カスタム」が追加されている](/images/muse-t3code-remote-mcp-connector/f82bb1c0547ad0ff.png)

*リンク済み一覧に「T3 Code（カスタム）」が表示された。解除や確認もこの画面から行える*

## 実機で読み取り・音声指示・Done 検知を試す

接続後に、テキストでの一覧と要約、スマホ音声通話からの指示送信、別スレッドでの Done 検知を順に動かしました。

### テキストチャットから複数スレッドの一覧と 3 行要約を取る

まず Muse のチャットへ次のプロンプトを送り、確認カードなしで複数スレッドを読めるか試しました。

```text
まず T3 Code の MCP 接続を list-tools 等で確認し、つながっていたら以下を試してください。
1. 最新のスレッドを 3 件だけ一覧表示する（limit=3）
2. 一番新しいスレッドの直近メッセージを少しだけ読んで 3 行で要約する
```

約 20 秒で、ドメイン確認カードは出ずに最新 3 件のスレッド一覧（タイトル・状態・モデル・更新時刻）と、直近メッセージの 3 行要約が返りました。

### スマホ音声通話から指示を送り、Done 検知で要約を受け取る

次にスマホ版 Muse アプリで音声通話をつなぎ、進行中の下書きに対する修正方針を口頭で伝えて「スレッドの方に流して修正させてくれる？」と話しかけました。
あわせて完了検知の確認として、Muse に別スレッド（`Muse Done検知テスト`）を起動させ、完了時に要約が届くかも個別に動かしています。

![スマホ版 Muse アプリの音声通話画面。口頭の修正指示を T3 スレッドへ送った応答と、別スレッドで実行した Done 検知テストの要約受け取りが表示されている](/images/muse-t3code-remote-mcp-connector/6660d8f3dd2addd3.png)

*スマホの Muse 通話画面。口頭で伝えた修正指示の送信（上枠）と、別スレッドで動かした Done 検知テストの要約受け取り（下枠）の両方が返った*

音声での修正指示と Done 検知テストは別スレッドで試した形ですが、Muse 側では指示送信も完了検知からの要約受け取りも通りました。

### T3 Code 側で届いた指示と完了表示を見る

音声で指示を出した直後に PC 側の T3 Code スレッドを確認すると、Muse から MCP 経由で送られた指示が `Agent` バッジ付きでそのまま届いていました。
そのまま人の操作を挟まずエージェントが処理を進め、`Worked for 1m 56s` で修正が完了しています。

![T3 Code のスレッドに Muse からリモート MCP 経由の指示が Agent バッジ付きで届き、1 分 56 秒で処理が完了した画面](/images/muse-t3code-remote-mcp-connector/4fffd8babbab1bda.png)

*T3 Code 側の表示。右上に `Agent` バッジ付きで指示が届き、左下のように自動処理が完了した*

## 検証して分かった扱い方

実際に動かしてみて、使い込むなら最初に押さえておきたい点が 3 つありました。

- **取得件数と読む範囲を絞る**: テストでも `limit=3` と「直近メッセージを少しだけ」と明示しました。長いスレッドをそのまま読ませると会話のコンテキストを圧迫するため、件数や範囲を添えて頼むほうが安定します
- **ポーリング監視の遅延を見込む**: `Muse Done検知テスト` の要約で Muse 自身も返してきたとおり、ポーリング型の完了確認は仕組みが単純な反面、確認間隔のぶん通知が遅れたり無駄な確認が増えたりします。長い作業を複数同時に待つときは確認間隔の設計が要ります
- **最初は `Read only` から試す**: 公開 HTTPS リレー経由で `agent.meta.ai` から手元の T3 Code へつなぐ構成なので、まずは `Read only` で一覧と要約だけ動かし、指示送信が必要になってから `Auto` へ広げる順番が安心です

## まとめ

T3 Connect の公開 HTTPS MCP URL を Muse のチャットから登録し、スマホ側の OAuth 認可とドメイン許可を通すだけで、チャットと音声通話から手元の T3 Code を操作できました。

テキストでの一覧・要約、スマホ音声通話からの指示送信、T3 Code 側での自動実行、別スレッドでの Done 検知と要約受け取りまで一通り動いています。
Muse 側のドメイン許可と T3 Connect 側の OAuth 権限は別レイヤーなので、扱うリポジトリに合わせて権限を段階的に広げられます。

すでに T3 Connect を有効にしている環境なら、まずは `Read only` 権限で Muse のチャットからカスタムコネクタ作成を依頼し、「最新スレッド 3 件を一覧して要約して」と投げてみてください。

## Trellis のこと

Trellis は、福岡でホームページの制作と、AI による業務の自動化に取り組んでいます。
記事は Zenn と、Trellis のサイトのブログの両方に載せています。

https://trellis-grow.com/?utm_source=zenn&utm_medium=referral&utm_campaign=muse-t3code-remote-mcp-connector&utm_content=card
