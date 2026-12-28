---
title: "OpenDesignのAIおみくじは残高$0のままGoプランのAPIまで使えた"
emoji: "⛩️"
type: "tech"
topics: ["opendesign", "deepseek", "kimi", "ai", "codingagent"]
published: false
published_at: 2026-12-28 09:00
publication_name: "trellis"
---

AI クリエイティブスイートの OpenDesign が、日本上陸にあわせて 2027 年 1 月 5 日まで「AIおみくじ」キャンペーンを実施しています。
無料ログインで DeepSeek や Kimi を使える **Go プラン 4 日間無料** が付き、試したところ残高 $0.00 のまま API 疎通まで通りました。

**この記事で分かること**

- OpenDesign の Go プランの内容と、年末年始キャンペーンの 3 つの特典
- おみくじを引いて 4 日間無料を受け取るまでの画面手順
- 残高 $0.00 で API キーを発行して DeepSeek を呼んだ検証結果と、つまずきやすい注意点

デスクトップアプリの導入手順や、招待ランキングの攻略は扱いません。

## OpenDesignと年末年始キャンペーンの全体像

Go プランの無料体験を試す前に、OpenDesign の構成とキャンペーンの条件を整理します。

### OpenDesignとGoプランの仕組み

OpenDesign は、デザイン・動画・ゲーム制作とコーディングエージェント連携をまとめたオープンソース（Apache-2.0、[GitHub](https://github.com/nexu-io/open-design)）の AI クリエイティブスイートです。

> Your Open-Source AI Creative Suite（日本語表示: オープンソース AI 創作スイート）

https://open-design.ai/

![OpenDesign 公式サイトのトップ画面。中央にロゴと「オープンソース AI 創作スイート」の見出し、その下にデザイン・Motion・ゲーム・マーケ・画像・動画の各ボタンと右上の Open Studio ボタンが並ぶ](/images/opendesign-jp-omikuji-go-4day-trial/6e9b70802b143223.png)

*OpenDesign 公式サイトのトップ画面（2026 年 12 月 27 日確認）*

デスクトップアプリ本体は無料で、手元の Claude Code や Codex などとつなぐ構成や自分の API キーを使う構成（BYOK）ならアカウントなしで動かせます。
一方、OpenDesign 側がホストするモデルをクレジット枠で使うのが商用クラウドの **OpenDesign Cloud** です。

今回の特典対象である **Go プラン** は、OpenDesign Cloud のなかで最も安価なテキスト・コーディング向けプランです。

https://open-design.ai/pricing/

- **通常料金**: 月額 $10（初月 $8）／年額は初年度 $84（月 $7、更新は年 $120）
- **クレジット枠**: 月間最大 $220 相当の Coding Plan クレジット
- **対象モデル（計 18 モデル）**: `DeepSeek V4.1 Flash Eco`（月最大 $220 相当）、`DeepSeek V4.1 Flash 1214`（月最大 $140 相当）、`Kimi K3.2 Flash Eco`（月最大 $140 相当）、`Kimi K3.2 Flash`（月最大 $100 相当）など
- **同時実行数**: テキスト 10 並列

画像・動画・音声・3D の各モデルや Claude・GPT の主力シリーズは上位プラン向けで、Go プランはコーディング向けの軽量モデルに絞られています。

### 年末年始キャンペーンの3つの特典と期間

日本公式 X アカウント（`@OpenDesignJapan`）が 2026 年 12 月 25 日に告知した「ポスト納め、AI初詣。」（AIおみくじ）キャンペーンは、**2026 年 12 月 25 日 0:00 〜 2027 年 1 月 5 日 23:59（JST）** に実施されています。

https://x.com/OpenDesignJapan/status/2136453752920105466

https://x.com/OpenDesignJapan/status/2136453755541520789

おみくじの運勢による抽選ではなく、日本国内から無料ログインした全員に Go プラン 4 日間無料が付与されます。

| 特典 | 内容 | 条件 |
| --- | --- | --- |
| 特典① 日本限定お年玉 | Go プラン 4 日間無料（既存 Go 契約者は利用枠をリセットできる Reset Card） | 日本国内限定・無料ログインのみ（クレカ不要・自動課金なし） |
| 特典② 1,000 名抽選 | Go プラン 1 ヶ月無料 | 無料ログイン＋おみくじ結果を X にシェア（または友達を 1 名招待） |
| 特典③ 招待ランキング | 上位 5 名で $10,000 クレジット山分け／6〜10 位に Pro 年間 | 専用リンクから友達が無料登録 |

## おみくじを引いてGoプラン4日間無料を受け取る手順

2026 年 12 月 27 日にブラウザで申し込んだ流れを、画面キャプチャつきでまとめます。

### 1\. キャンペーンページでおみくじを引く

キャンペーンページを開くと、上部に 3 つの特典、中央に X の ID 入力欄と「甘口・辛口・激辛」の切り替えボタンが表示されます。

https://open-design.ai/jp-campaign/

![OpenDesign Japan 2027 キャンペーンページのトップ画面。特典①の Go プラン 4 日間無料カードと、下部の「鍵垢・投稿が少ない方はこちら」リンクを赤枠で示している](/images/opendesign-jp-omikuji-go-4day-trial/c7e5a0368656878e.png)

*キャンペーンページのトップ画面。公開の X アカウントを使わない場合は下部のリンクから進められる*

公開の X ID を入れて引くこともできますが、X ID を入れたくない場合や鍵アカウントの場合は **「鍵垢・投稿が少ない方はこちら」** を押します。
今回はこちらのモードで表示されるタグから該当するものを選び、「鍵垢限定おみくじを引く」を押しました。

15 秒ほど待つと、おみくじカードが生成されます。

![鍵垢モードで生成された大吉のおみくじカード。下部 5 項目が水引でぼかされ、「水引をほどいて全文を見る Go プラン 4日間無料お年玉（クレカ不要）」ボタンを赤枠で示している](/images/opendesign-jp-omikuji-go-4day-trial/67caf351d5f5202f.png)

*おみくじの結果画面。下半分の 5 項目は水引で隠されており、中央のボタンからログインへ進む*

### 2\. おみくじ結果から無料ログインする

カード中央の **「水引をほどいて全文を見る」** を押すと、ログインモーダルが開きます。
認証方法は Google・Apple・メールアドレスの 3 種類です。

![「無料ログインで水引をほどく」モーダル。Google・Apple・メール認証のボタンの下にある、クレカ不要・自動課金なしの注意書きを赤枠で示している](/images/opendesign-jp-omikuji-go-4day-trial/222feed4666bbc97.png)

*ログインモーダル。カード登録不要、4 日後の自動移行なし、解約手続き不要と明記されている*

「Google で続ける」を押すと OpenDesign Cloud のログイン画面（Google・GitHub・Apple・メール対応）へ移るので、そこでもう一度「Google で続行」を選びました。

認証が終わると元のキャンペーンページに戻り、おみくじ全文の 5 項目が開きます。
カードの下に「お年玉 Go プラン 4日間無料を受付しました」と表示されれば申し込みは完了です。

## 残高$0のままGoプランのAPIが動くか検証した結果

公式ポストの返信欄には「入金しないと API キーが作れず 4 日間無料を使えない」という[英語の投稿](https://x.com/hoshicameron/status/2136486172453171478)もありました。
課金やカード登録なしで API まで使えるのか、ログイン直後に管理画面から確認しました。

### ダッシュボードでのGoトライアル反映確認

ログイン後、[OpenDesign Cloud のダッシュボード](https://open-design.ai/cloud/dashboard)を開くと、すでに **Go トライアル中** に切り替わっていました。
2026 年 12 月 27 日 0:50 JST に登録したところ、終了時刻は **2026 年 12 月 31 日 0:50 JST** とちょうど 4 日後に設定されています。

![OpenDesign Cloud のダッシュボード画面。上部に「Go トライアル中 · 2026年12月31日 0:50 JST に終了」、下部に Coding Plan クレジット 100% と従量制クレジット $0.00 を赤枠で示している](/images/opendesign-jp-omikuji-go-4day-trial/b4226c7170c739ea.png)

*ダッシュボードの「プランと残高」。Coding Plan クレジットの 5 時間枠と 7 日枠が 100% で付与されていた*

OpenDesign Cloud では、Go の定額枠である **Coding Plan クレジット**（5 時間・7 日枠）と、チャージ式の **API wallet / 従量制クレジット** が別枠です。
受付時の案内には「反映まで 1〜2 分」とありますが、今回は 1 分待たずに反映されました。

### APIキー発行とDeepSeek呼び出しの疎通確認

次に左メニューから [API キー画面](https://open-design.ai/cloud/api-keys)を開きました。
API wallet の残高は **$0.00** のままですが、画面の「手動接続」欄に次の 3 形式のエンドポイントが並んでいます。

- **Chat Completions（OpenAI 互換）**: Base URL `https://amr-link.open-design.ai/v1`（推奨: DeepSeek Harness、OpenCode、Hermes Agent）
- **Responses（OpenAI 互換）**: 推奨ツールに Codex と記載
- **Messages（Anthropic 互換）**: 推奨ツールに Claude Code と記載

![OpenDesign Cloud の API キー管理画面。API wallet $0.00 の表示と、Chat Completions・Responses・Messages の各形式および Base URL を赤枠で示している](/images/opendesign-jp-omikuji-go-4day-trial/0834bbb9ffead474.png)

*API キー画面。残高 $0.00 のまま右下の「キーを作成」ボタンを押せる*

「キーを作成」からテスト用のキーを発行したところ、入金やカード登録を求められずにそのまま作成できました。
完全なキー文字列は作成時のダイアログに一度しか表示されないため、その場でコピーしておきます。

まず `GET /v1/models` で、自分のキーから参照できるモデル ID を確認します（以下は bash 向けの記法です。PowerShell の場合は `curl.exe` を使い、行継続を `` ` `` に置き換えます）。

```bash
curl https://amr-link.open-design.ai/v1/models \
  -H "Authorization: Bearer <YOUR_API_KEY>"
```

HTTP 200 でモデル一覧が返ったため、続いて `deepseek-v4.1-flash-eco` に最小リクエストを送りました。

```bash
curl https://amr-link.open-design.ai/v1/chat/completions \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash-eco",
    "messages": [{"role": "user", "content": "Say OK in one word."}],
    "max_tokens": 16
  }'
```

こちらも HTTP 200 で応答が返り（入力 36 / 出力 16 トークン）、左メニューの「使用量」を開くと無料枠で処理されていました。

![OpenDesign Cloud の使用量画面。deepseek-v4.1-flash-eco の呼び出し記録があり、消費クレジット欄に打ち消し線つきの −$0.0001 と「Coding Plan に含まれます」を赤枠で示している](/images/opendesign-jp-omikuji-go-4day-trial/99e31f477089b921.png)

*使用量ログ。`deepseek-v4.1-flash-eco` の利用が「Coding Plan に含まれます」として処理された*

2026 年 12 月 27 日時点・日本国内からの検証では、残高 $0.00 のまま API キー発行とモデル呼び出しまで問題なく動きました。

## 申し込んで分かった4つの注意点

- **結果画面の下部ボタンから別ドメインに飛ぶとエラーになる**: 申し込み完了後に出る「2027年最初の AI 作品を作る →」は `https://open-design.app/` へのリンクで、直後に開くと「セッションを確認できません」と表示されました。管理画面は [OpenDesign Cloud のダッシュボード](https://open-design.ai/cloud/dashboard)を直接開くのが確実です。
- **Go プランはテキスト・コーディング向け 18 モデルが対象**: 画像・動画・音声・3D の各モデルや Claude・GPT の主力シリーズは対象外です。
- **1 人 1 アカウント・日本国内限定**: 開催要項では複数アカウントの作成や不正な招待は無効対象と明記されています。
- **受付期限と無料期間**: キャンペーン受付は 2027 年 1 月 5 日 23:59 JST まで、無料体験は登録時点から 4 日間です。期間終了後の自動課金はありません。

## まとめ: 年末年始にDeepSeekやKimiのAPIを無料で試す手順

- **全員対象**: おみくじの運勢にかかわらず、日本国内から無料ログインするだけで Go プラン 4 日間無料が付与される
- **残高 $0 で API 疎通まで可能**: ダッシュボードで Go トライアルの付与を確認したあと、残高 $0.00 のまま API キー発行と `deepseek-v4.1-flash-eco` の呼び出しが通った
- **入口に注意**: 結果画面の別ドメインリンク（`open-design.app`）ではなく、[OpenDesign Cloud のダッシュボード](https://open-design.ai/cloud/dashboard)から管理画面に入る

2027 年 1 月 5 日までに試すなら、[キャンペーンページ](https://open-design.ai/jp-campaign/)からログインし、ダッシュボードで Go トライアルの反映を確認してみてください。
続いて [API キー画面](https://open-design.ai/cloud/api-keys)でキーを発行し、`GET /v1/models` と `deepseek-v4.1-flash-eco` の疎通を試すと、4 日間無料の手触りを数分で確かめられます。

## Trellis のこと

Trellis は、福岡でホームページの制作と、AI による業務の自動化に取り組んでいます。
記事は Zenn と、Trellis のサイトのブログの両方に載せています。

https://trellis-grow.com/?utm_source=zenn&utm_medium=referral&utm_campaign=opendesign-jp-omikuji-go-4day-trial&utm_content=card
