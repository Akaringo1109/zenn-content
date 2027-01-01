---
title: "T3 Code の Wrapped 2026 で、私のエージェント活用は上位 7% だった"
emoji: "🎁"
type: "tech"
topics: ["t3code", "aiagent", "claudecode", "opencode"]
published: false
published_at: 2027-01-01 09:00
publication_name: "trellis"
---

T3 Code の Wrapped 2026 に、私のエージェント活用の数字が出ていました。
直近 30 日で T3 Code に使った額は $4,518（API 価格換算）で、利用者の上位 7% に入っています。
ツール全体では、API 価格換算で $35,174 相当のエージェントを動かしていました。

この額をそのまま払ったわけではないので、金額のからくりと、数字に含まれないものまでまとめます。

この記事で分かることは次の 3 つです（T3 Code の基本的な使い方やインストール手順は書きません）。

- 私が T3 Code をどれだけ使い、どれだけエージェントを動かしているか
- $35,174 の内訳と、実際に支払った額との違い
- Wrapped の数字に含まれないもの（T3 の外や、ほかの環境で動かした分）

## T3 Code の Wrapped 2026 で見えた数字

T3 Code の Wrapped 2026 は、その年のモデルや時間帯、エージェントの動きをカードで振り返る機能です。
私は 2026 年 10 月 1 日に T3 Code と herdr に移り、10 月 2 日から使い始めました。
環境の作りは前の記事にまとめています。

https://zenn.dev/trellis/articles/t3code-herdr-mobile-agents

### 開き方

画面の左下にあるギフトのアイコンを押すと、Wrapped 2026 の入り口が開きます。
右下の「Start」を押すと、カードが始まります。

![T3 Code の画面の左下に並ぶアイコンの列。ギフトのアイコンを赤枠で囲んでいる](/images/t3code-wrapped-2026/2bab5b8137d444fe.png)

*ギフトのアイコンは、設定や使用量のアイコンの右にある*

![Wrapped 2026 の入り口の画面。「Your year in T3 Code.」の文字と大きな T3 のロゴ、右下に Back・Connect devices・Start のボタンがある](/images/t3code-wrapped-2026/9a315daf130a5d9e.png)

*入り口の画面。右下の Start を押すとカードが始まる*

コマンドパレットから「Open Wrapped 2026」を選んでも、チャットの入力欄に `/wrapped` と入れても開けます。
モバイル版では、Usage の画面の上部にあります。
入り口の「Connect devices」は、ほかのコンピューターの履歴もまとめるときに使うボタンです。

2026 年 12 月 27 日に、Windows 11 のデスクトップ版 T3 Code 0.1.18（Beta）で確認しました。

### カードに出た私の数字

最後のカードには、1 年分の数字がまとまって出ました。

![4 枚目の共有カード。黒いカードの左上に「My main model Opus 5.5 for 63 days」と利用の積み上げ棒グラフ、右上に「7 agents at once」、その下に「3 PM my busiest hour」、下段に「4,427 prompts」「276 prompts in one thread」「79 active days」が並ぶ。下に Close、Dark/Light の切り替え、Back、Replay、Copy Image、Save PNG のボタンがある](/images/t3code-wrapped-2026/6eb6aafc281c363e.png)

*共有カード。モデル名の下の積み上げ棒グラフには Claude・Codex・Gemini・OpenCode の内訳が色分けされている*

- プロンプト数: 4,427（1 つのスレッドでは 276）
- 動いた日数: 79 日
- 同時に動かしたエージェント: 最大 7
- 一番プロンプトが多い時間: 3 PM
- 主に使ったモデル: Opus 5.5（63 日）

10 月 2 日から 12 月 27 日までは 87 日なので、79 日はそのうち約 9 割です。
1 日平均にすると、約 51 本のプロンプトを送っています。
1 つのスレッドに 276 本送ったものもありました。

同時に動かしたエージェントの最大 7 は、T3 Code のスレッドの範囲です。
ふだんは 5 並列ほど、サーバー側では 30 並列ほどで回すこともあります。

https://zenn.dev/trellis/articles/typeless-opencomm-voice-ai

### 1 枚目と 3 枚目のカード

1 枚目のカードは、使い始めた時期とプロンプト数です。
「You started before 77% of people.」と「You've sent 4,426 prompts since.」と出ました。
利用者の 77% より先に使い始めたことになります。

![1 枚目のカード。「You started before 77% of people.」と「You've sent 4,426 prompts since.」、下に利用者が始めた時期の棒グラフがあり、縦線で You October 2 の位置を示している](/images/t3code-wrapped-2026/5b3b621c77494e75.png)

*下の棒グラフは「今日の利用者のうち、どれだけの人が先に始めていたか」。縦線が自分の位置（10 月 2 日）*

3 枚目のカードは役割の名前です。
私には「You're the Free Agent」と付き、下に「4,427 prompts this year.」とありました。

![3 枚目のカード。紫の背景に「You're the Free Agent」と「4,427 prompts this year.」、下に 3D の棒グラフ](/images/t3code-wrapped-2026/32f36b0a0e045c0f.png)

*役割の名前と、その年のプロンプト数*

「Free Agent」がどんな使い方を表すかは、画面にも公式ドキュメントにも説明が見つかりませんでした。
1 枚目は 4,426 件、3 枚目は 4,427 件と、プロンプト数が 1 件だけずれていました。

## 金額は $35,174 相当で上位7%入り

2 枚目のカードには「Your tools came to at least $35,174.」と出ました。
続けて「Top 7%. You spent $4,518 in T3 Code in the last 30 days.」とあります。

![2 枚目のカード。黄色の背景に「Your tools came to at least $35,174.」、その下に「Top 7%. You spent $4,518 in T3 Code in the last 30 days.」、左下にノート PC とヒートマップ風の絵、右に金額が大きく出ている](/images/t3code-wrapped-2026/7ff3a0556d2572be.png)

*ノート PC の絵と金額。画面に出ていた環境の ID は灰色で伏せている*

金額は、API の定価で換算した額です。
公式ドキュメントにこう書かれています。

> Prices are API-equivalent estimates, not what you paid, and start when T3 Code began storing token counts.
>
> 訳: 価格は API 等価の推定値で、あなたが支払った額ではない。T3 Code がトークン数を保存し始めたときから数える。

https://t3.codes/docs/usage#see-your-year-in-wrapped

私は Claude や OpenCode の Go プランなどの定額サブスクに入っており、この額をそのまま払っているわけではありません。
サブスクの範囲で回しているので、実際の支払いはもっと少ないです。
ただ、サブスクの料金と比べると、$35,174 分の計算資源を使っていることになります。

画面の下の注釈には「At API prices since October 19, not what you paid.」とありました。
公式ドキュメントには、価格は T3 Code がトークン数を保存し始めたときから数えるとあります。
この環境では、10 月 19 日がその時期にあたります。
それより前の分は金額に入っていません。

もう一つの注釈は「The ranking only compares what people spent in T3 Code.」です。
順位は T3 Code で使った額だけで比べています。

直近 30 日の T3 Code 分が $4,518 で、上位 7% に入りました。
ここまでの使い方を 3 か月でしているので、世界の T3 Code 利用者の中でもトップ層に入っていると言えます。

## 数字の内訳: T3 Code の外で動かした分のほうが多い

T3 Code の使用量は、T3 Code のスレッドだけを数えているわけではありません。
公式ドキュメントには、対応するエージェントのローカル履歴を、接続した環境から集計すると書かれています。

> Usage aggregates history across Codex, Claude Code, Grok Build, OpenCode, Antigravity, GitHub Copilot, Pi, and Muse Code from your selected environments.
>
> 訳: 使用量は、選んだ環境にある Codex・Claude Code・Grok Build・OpenCode・Antigravity・GitHub Copilot・Pi・Muse Code の履歴をまとめて集計する。

T3 Code の Usage の集計を、直近 30 日（11 月 28 日〜12 月 27 日）で見ると次のようになっていました。

| ツール | API 価格換算 |
| --- | --- |
| Claude | 約 $19,960 |
| Cursor | 約 $752 |
| Antigravity | 約 $274 |
| Codex | 約 $109 |
| OpenCode | 約 $15 |
| 合計 | 約 $21,110 |

Wrapped の画面では、直近 30 日の T3 Code 分が $4,518 でした。
T3 Code 分は合計の 2 割ほどで、残りの 8 割は T3 Code の外で動かしたエージェントの分です。

herdr やコマンドラインから直接動かした分、Antigravity や Cursor など別のツールで動かした分も含まれています。
私の使い方では、T3 Code の外で動かしている分のほうが金額では大きくなっています。

## 数字に含まれないもの（下限として読む）

Wrapped の数字は「少なくともこれだけ」の下限です。
次のものは入っていません。

- 接続していない環境で動かした分。サーバー側では 30 並列ほど回すこともありますが、つないでいないサーバーの分は入りません
- T3 が読めないツールや、使用量の記録がないもの。画像生成・音声合成・直接の API 呼び出しなどは対象外です
- 保持期間より前の分。T3 の使用履歴は既定で 92 日だけ保持します。私は 10 月 1 日からなので今回は収まっていますが、1 年分のデータではありません
- トークン数を保存し始める前の分。私の環境では 10 月 19 日より前の利用は金額に入りません
- T3 の DB に残っていない分。プロンプト数や同時実行数は T3 のスレッドから数えているので、DB を整理すると欠けます

古い T3 Code の環境や、使用権限を渡していないエージェントの分は欠ける、と公式ドキュメントにも書かれています。
つまり、$35,174 も「上位 7%」も、実態より小さく出ているはずです。
この数字で上位 7% なら、実際のエージェント活用はもっと上になります。

## まとめ: T3 Code の利用額で上位 7%、実際の活用はさらに上

- T3 Code の Wrapped 2026 で、直近 30 日の利用額 $4,518（API 価格換算）は利用者の上位 7% だった
- ツール全体では $35,174 相当（10 月 19 日以降、API 価格換算）。定額サブスクで回しているので、実際の支払いはもっと少ない
- 直近 30 日の全ツール合計は約 $21,110 で、T3 Code 分はその 2 割ほど。8 割は T3 Code の外で動かしたエージェントの分
- 数字は接続環境のローカル履歴の分だけ。サーバー側や、T3 が読めないツール、保持期間より前の分は入らないので、実態はさらに大きい可能性がある
- T3 Code を 3 か月でここまで使っており、利用額で上位 7% という数字は、Trellis のエージェント活用が世界の T3 Code 利用者の中でもトップ層に入っていると言える

T3 Code を使っている人は、Usage の画面で自分の内訳を見て、Wrapped 2026 を開いてみてください。
ほかの PC やサーバーも「Connect devices」でつないでおくと、次はその分も集計に入ります。

## Trellis のこと

Trellis は、福岡でホームページの制作と、AI による業務の自動化に取り組んでいます。
記事は Zenn と、Trellis のサイトのブログの両方に載せています。

https://trellis-grow.com/?utm_source=zenn&utm_medium=referral&utm_campaign=t3code-wrapped-2026&utm_content=card
