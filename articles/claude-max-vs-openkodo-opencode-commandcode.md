---
title: "OpenKodo の「月 $1,250 枠」は本当にお得？本家 Max と仕様比較"
emoji: "⚖️"
type: "tech"
topics: ["claudecode", "openkodo", "opencode", "commandcode", "ai"]
published: true
published_at: 2026-12-08 09:00
publication_name: "trellis"
---

Claude Pro（月 $20）から Max（月 $100）への切り替えを検討中、「月 $99 で最大 $1,250 分使える」という OpenKodo を知りました。
魅力的に見えて仕様を調べたところ、Claude 上位モデルを使う前提ならやはり本家 Max 一択だと分かりました。

福岡で AI による業務改善や自動化、Web 制作などに取り組んでいる Trellis です。
2026 年 12 月 7 日時点の公開仕様から、両者の実質的な枠の差を辿りました。

**この記事で分かること**

- OpenKodo の「月 $1,250 枠」で Claude モデルに適用される実際の条件
- OpenKodo Max と本家 Claude Max の仕組み・上限の違い
- フロンティアモデル中心のときサードパーティーより公式が得になる理由

同条件の速度・容量実測、Haiku 単体の利用、導入手順は扱いません。

## 検討のきっかけと OpenKodo の「月 $1,250 枠」

発端は 2026 年 12 月 7 日（UTC 12 月 6 日）に見かけた X 投稿でした。

@GMIDave 氏の投稿では、OpenKodo Max が月 $99（12 月 31 日まで初月 20% オフの $79.20）で単一モデル最大 $1,250 分まで使えると紹介されていました。

> holy sh\*t, openkodo's plans just got REALLY interesting 👀
> you can now get started on @OpenKodo with lite for just $4.99/month
> or go max for $99/month, with 5x the usage of pro and up to $1,250 in usage on a SINGLE model
> even better, max is 20% OFF your first month ($79.20) until december 31
> let me show you around 😗
>
> 訳: OpenKodo のプランが一気に面白くなった。Lite は月 $4.99 から、Max は月 $99（12 月 31 日まで初月 20% オフの $79.20）で Pro の 5 倍、単一モデル最大 $1,250 分まで使える。

https://x.com/GMIDave/status/2129637382244692156

![@GMIDave 氏の OpenKodo Lite・Max プラン紹介ポスト](/images/claude-max-vs-openkodo-opencode-commandcode/8dfbefbf6c6cf393.png)

*きっかけになった X 投稿のキャプチャ（Jina AI と実画面で確認）*

本家 Max とほぼ同じ月 $99 で $1,250 分使えるなら、OpenKodo のほうがずっとお得に見えます。
本当に Claude 上位モデル（Opus・Sonnet・Fable）をその容量で使えるのかを確かめるため、本家 Max（$100）と条件を並べて検証しました。

![誰のための比較か: Claude 上位モデルを使う開発者が OpenKodo Max と本家 Max を比べる構図](/images/claude-max-vs-openkodo-opencode-commandcode/7111f5adf1906dd4.png)

*Claude Pro（$20）からの増額を検討中の開発者が、OpenKodo Max と本家 Max を比べる整理*

OpenKodo は複数の AI モデルを 1 本の API キーと定額プランでまとめて提供するサービスです。
Anthropic 互換と OpenAI 互換の API を備え、Claude Code や OpenCode、Cline などから接続できます。

> Ship more. Spend less.
> Your coding agent needs one thing: room to finish.
>
> 訳: もっと出し切って、出費は抑える。コーディングエージェントに必要なのは「やり切れる余白」ただ 1 つ。

https://openkodo.dev/

![OpenKodo 公式サイトのトップ画面](/images/claude-max-vs-openkodo-opencode-commandcode/4b21f88cf94b51f5.png)

*OpenKodo 公式サイトのトップ画面*

### $1,250 の対象はオープンモデル中心で、Claude 旗艦は未掲載

OpenKodo の公式サイト（2026 年 12 月 7 日確認）を見ると、「月 $99 で $1,250 分」という見出しと Claude の公開条件のあいだに大きな開きがありました。

料金ページにある Max プランのモデル別上限表（10 モデル）では、モデルごとに上限額が分かれています。

- $1,250 上限: DeepSeek V4.1 Flash、DeepSeek V4.1 Flash Eco、GLM-5.3、Hunyuan 4 Flash
- $875 上限: DeepSeek V4 Pro、GLM-5.3 Flash、Hunyuan 4
- $250 上限: Claude Haiku 5.5
- $150 と $125 の上限: MiniMax M4（$150）、GLM-5.3 FlashX（$125）

料金ページには Pro 以上で GPT と Claude の最上位モデルが使える趣旨の説明があります。
しかし、Claude Opus・Sonnet・Fable や GPT 旗艦モデルの上限額は料金表に載っておらず、全 34 モデルの一覧ページで確認できた Claude も Haiku 5.5 のみでした。

https://openkodo.dev/pricing

![OpenKodo 料金ページの Go・Pro・Max プラン比較](/images/claude-max-vs-openkodo-opencode-commandcode/b298af387bc579b0.png)

*OpenKodo 料金ページの表記。Pro・Max カードには Claude 最上位モデル対応の旨が書かれている*

https://openkodo.dev/models

![OpenKodo モデル一覧ページで絞り込んだ Claude の掲載範囲](/images/claude-max-vs-openkodo-opencode-commandcode/e02c574718aae7c6.png)

*OpenKodo モデル一覧（全 34 件）。CLAUDE タブは 1 件のみで Claude Haiku 5.5 が載っている*

![OpenKodo Max のモデル別上限内訳図](/images/claude-max-vs-openkodo-opencode-commandcode/9bd24a20d0e09786.png)

*OpenKodo Max（月 $99）の上限配分。最大 $1,250 枠が付くのはオープンモデル中心で、Claude 上位モデルは未掲載*

さらに公式 FAQ によると、複数モデルを併用するとプラン枠は按分されます。
Max には 5 時間枠 32%（$400）と 7 日枠 50%（$625）の制限もあり、DeepSeek や GLM をすでに別サービスで使っている場合は役割も重なります。

:::details OpenKodo の全 4 プランとローリング上限一覧（2026-12-07 確認）
| プラン | 月額 | 月間上限（定価換算） | 5 時間枠 | 7 日枠 |
| --- | --- | --- | --- | --- |
| Lite | $4.99 | $40 | 25% | 50% |
| Go | $9.90 | $100 | 25% | 50% |
| Pro | $19.90 | $250 | 20% | 40% |
| Max | $99.00 | $1,250 | 32%（$400） | 50%（$625） |
:::

### OpenKodo の運営情報で事前に確認したい点

About ページでは「バンコクと EU を拠点とする少人数の分散チーム」と紹介されていますが、法人名・登記国・住所・代表者は確認できませんでした。
利用規約の施行日は 2026 年 12 月 6 日、プライバシーポリシーは 2026 年 11 月 30 日であり、公開から日が浅い段階です。

API キーやソースコードを預ける前に、運営主体や継続性も確認しておきたい点です。

## 本家 Claude Max（$100）と OpenKodo Max（$99）を数字で比べる

2026 年 12 月 7 日時点で公開されている料金とモデル一覧をもとに、OpenKodo Max と Anthropic 公式 Max を並べました。

比較の基準となる Anthropic 公式の個人向けプランでは、Pro（月 $20・年払い月換算 $17）、Max（月 $100）、Ultra（月 $200・旧 Max 20x）に Claude Code が含まれます。

https://claude.com/pricing

ここで注意したいのは、両者で「上限の物差し」そのものが異なる点です。
OpenKodo は各モデルの API 定価で金額上限（ドル）を切る方式、本家は Pro 基準の倍率で上限を切る方式のため、単純なドル換算額だけで同じ土俵に並べることはできません。

| 比較項目 | OpenKodo Max | Anthropic 公式 Claude Max |
| --- | --- | --- |
| 月額料金 | $99（初月 $79.20） | $100 |
| 上限の決め方 | API 定価換算の金額キャップ | Pro 基準の倍率制（Pro の 5 倍） |
| 公称の上限目安 | モデル別最大 $1,250 分 | 5 時間・週間とも Pro の 5 倍枠 |
| Claude Haiku 5.5 | 最大 $250 分 | 公式枠内で利用可 |
| Claude Sonnet・Opus | 料金表・一覧に上限未掲載 | 公式枠内で利用可 |
| Claude Fable | 料金表・一覧に上限未掲載 | 週間枠の半分まで可 |
| 枠の配分と付帯特典 | 全モデル共有の按分制 | Console API クレジット月 $100 付帯 |

見かけの金額枠が大きい OpenKodo Max でも、Claude 上位モデルには明確な上限表がなく、公開されている Haiku 5.5 も $250 が天井です。

OpenKodo は API 定価換算で上限を区切る構造のため、単価の高い Claude 上位モデルほど枠を保ちにくくなります。
一方、本家 Claude Max は「Pro の 5 倍」という独自の倍率枠に加え、条件付きの Console API クレジット月 $100 分が組み合わさる構造です。

## 補足：OpenCode と Command Code での Claude の扱い

今回の比較にあわせて確認した、他のマルチモデル型サービス 2 つの条件も補足としてまとめます。
いずれも本文のような 1 対 1 比較ではなく、Claude 目当ての乗り換え候補になるかを確かめたメモです。

### OpenCode（Go・Console）の仕様と本家枠連携の留保

OpenCode Go（月 $10）の Claude は Haiku 5.5 のみで上限は月 $15 分、上位の Go Plus（月 $40）でも Sonnet・Opus は定額の対象外です。

従量課金の OpenCode Console（旧 Zen）で Sonnet や Opus を使う場合は、API 定価に加えてクレジット購入時に 4.6% + $0.31 の決済手数料が上乗せされます。

https://opencode.ai/docs/console/go/

https://opencode.ai/docs/console/billing/

また、本家の定額サブスクを外部ツールから消費する運用には規約と案内の両面を確認しておく必要があります。
Anthropic の規約上、第三者の開発者が Free・Pro・Max の認証情報でユーザーのリクエストを通すことは認められておらず、OpenCode も過去に該当プラグインを削除した経緯があります。

一方で Anthropic ヘルプセンターでは、2026 年 6 月 15 日の更新でサードパーティアプリ等のサブスク枠消費に関する変更が一時停止され、現時点では従来どおり枠を消費する扱いと案内されています。

OpenCode 2.2.3 以降には Claude Code のログインを使う Claude Agent プロバイダがありますが、規約面と仕様変更の可能性には注意が必要です。

### Command Code（Max 10×・20×）の上限分離

修正履歴から書き方の好みを学ぶ CLI「Command Code」にもマルチモデル定額プランがありますが、月額とは別に決済手数料（processing fee）がかかります。

安価な Go（$1/月）や GOAT（$10/月）、Pro（$20/月）はオープンモデル中心または Opus・Fable が別途課金であり、Claude 上位モデルを枠内で使うなら Max 以上が対象です。

ただし Max 10×（$100/月）は月間クレジット枠 $150 分のうち、Claude Opus や Fable を含むプレミアムモデルの上限は月額と同額の $100 分に区切られています。

Max 20×（$200/月）も月間枠 $300 分に対してプレミアム上限は $200 分であり、見かけの上限より Claude 上位モデルの枠が小さい点は OpenKodo と似ています。

https://commandcode.ai/pricing

https://commandcode.ai/docs/plans/max

## 実質いくらか：月 $100 の本家 Max は第三者試算で約 $5,900 相当

ここまで見てきたとおり、サードパーティー製サービスでは Claude 上位モデルの上限が見えないか、月額と同額前後で頭打ちになります。
では、対する本家 Max（月 $100）の「Pro の 5 倍」という枠は、API 定価に換算するとどれくらいの規模になるのでしょうか。

本家プランは公式にトークン量を非公表としていますが、SemiAnalysis のレポート「Anthropic Subscriptions Offer 5x+ More Value Than OpenAI」に具体的な量感の試算があります。

同レポートでは、プロンプトキャッシュを含むエージェント用途で上限まで使うと、月 $20 の Pro でも Opus 定価換算 約 $1,178/月 相当（約 29 億トークン）になると見積もられています。

この試算を前提に、Pro の 5 倍枠を持つ本家 Max（$100）を単純に 5 倍すると **約 $5,900 相当** になります。
同じ調査では $200 プランも約 $12,000 相当と試算されており、Claude Haiku 上限 $250（最大枠 $1,250）の OpenKodo Max と比べると **$5,000 単位の開き** があります。

https://semianalysis.com

![API 定価キャップの OpenKodo と倍率枠＋付帯クレジットの本家 Max の対比](/images/claude-max-vs-openkodo-opencode-commandcode/5f1cb2c4b045e70e.png)

*OpenKodo の API 定価キャップ構造と、本家 Max の「Pro の 5 倍枠＋月 $100 API クレジット」の対比*

ただしこの数値はキャッシュを多用する作業で上限まで使い切った場合の第三者試算です。
公式の保証値ではなく、モデル構成や作業量によって変動する参考値として見る必要があります。

さらに本家 Max には、倍率枠とは別に月 $100 分の Console API クレジットが付帯します。
加入から 7 日後に Console 組織をリンクして申請でき、未使用分は毎月失効するものの、API キー経由の外部ツール利用にも充てられます。

https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-and-team-plans

## まとめ：Claude なら本家一択、フロンティアモデルは公式が一番お得

- Claude の上位モデル（Opus・Sonnet・Fable）を使うなら、選ぶべきは本家 Claude Max（月 $100）の一択です。
- OpenKodo Max（月 $99）の「最大 $1,250 分」はオープンモデル向けであり、Claude 上位モデルの上限額は料金表に未掲載（Haiku 5.5 は $250 上限）です。
- 第三者試算では Pro（$20）が Opus 換算 約 $1,178/月、5 倍枠の本家 Max（$100）は単純計算で **約 $5,900 相当** となり、同じ月 $100 前後でも $5,000 単位の差があります。
- 補足で確認した OpenCode Go や Command Code Max でも、Claude 上位モデルは定額対象外か月額と同額の上限で止まります。

X などを見ているとサードパーティーの「$99 で $1,250 分」といった見出しが目立ち、本家 Max のほうが高そうに見えることがあります。
しかし、実際に調べると本家 Max の $100 枠は第三者試算で $5,000 単位の容量があり、プロンプトキャッシュを使う開発では別次元の余裕があります。

フロンティアモデルを中心に開発や設計を回すなら、API 定価換算で上限を区切るサードパーティーより、本家公式プランを選ぶほうが確実に有利です。
どのプロバイダーが一番お得か迷ったときも、フロンティアモデル目的なら「やっぱり公式が一番お得」と言い切れます。

逆に DeepSeek や GLM などのオープンモデルで大量に処理したいときは、月 $10 前後の OpenCode Go や Command Code GOAT・MOAT を補助にするほうが合理的です。

今回の整理は 2026 年 12 月 7 日時点の公開仕様と第三者試算に基づく比較であり、実際に課金して上限や速度を実測したものではありません。
まずは直近 1 か月の利用履歴を確認し、Claude 上位モデルの比重が高ければ迷わず本家プランを軸に検討できます。

## Trellis のこと

Trellis は、福岡でホームページの制作と、AI による業務の自動化に取り組んでいます。
記事は Zenn と、Trellis のサイトのブログの両方に載せています。

https://trellis-grow.com/?utm_source=zenn&utm_medium=referral&utm_campaign=claude-max-vs-openkodo-opencode-commandcode&utm_content=card
