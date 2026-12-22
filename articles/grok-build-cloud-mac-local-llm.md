---
title: "Grok Build の仮想 Mac にローカル LLM を立てて Windows から呼ぶ"
emoji: "🖥️"
type: "tech"
topics: ["llm", "local-llm", "llama-cpp", "macos", "ai"]
published: true
published_at: 2026-12-22 09:00
publication_name: "trellis"
---

Grok Build に仮想 Mac が付いてくる、という X の投稿を見ました。
Mac mini などの物理的なマシンを用意しなくても、クラウド上の Mac にローカル LLM を入れられるのではないかと考えました。

試したところ、Windows PC の Grok Build Desktop から、仮想 Mac の中で動くローカル LLM に接続できました。
仮想 Mac に llama.cpp を入れ、OpenAI 互換 API を Windows の `127.0.0.1:8080` から呼び出せました。

![Windows のブラウザで localhost:8080 を開き、仮想 Mac 上のローカル LLM と対話している画面](/images/grok-build-cloud-mac-local-llm/b67e6b6329fb75c0.png)

*Windows のブラウザから `http://127.0.0.1:8080` を開き、仮想 Mac 上のローカル LLM と対話しているところ*

**この記事で分かること**

- Grok Build の仮想 Mac にローカル LLM を立てる手順
- Windows PC から仮想 Mac のローカル LLM を呼び出す構成
- 仮想 Mac をローカル LLM の実行先に使うときの制約

## Grok Build の仮想 Mac とは

Grok Build は、xAI の AI エージェントに開発作業を任せられるツールです。
Web 版とデスクトップアプリの Grok Build Desktop があります。
実行先にクラウドの仮想マシンを選べ、macOS の Cloud Agent を使うとクラウド上の仮想 Mac でエージェントを動かせます。

2026 年 12 月、Grok Build の公式アカウント（@build）が次のように発表しました。

> We gave Grok Build a Mac. Cloud Agents can now run in parallel across every OS.
>
> 訳: Grok Build に Mac を持たせた。Cloud Agents をあらゆる OS で並行して動かせるようになった。

https://x.com/build/status/2133990381687918854

投稿では、Xcode で iOS アプリをビルドし、Simulator でテストし、PR 用のデモを録画できることも挙げられています。

https://docs.grok.com/build/agents-window/cloud-agent/macos

公式ドキュメントでは、macOS Cloud Agents は現在ベータです。
Cloud Agents を含むプランなら、ベータの間は追加料金なしと説明されています。

### 起動できた環境

個人の Pro プランで、Web 版の Grok Build（`cursor.com/agents`）から実行先を Cloud、OS を macOS、モデルを Auto にしてエージェントを起動できました。
エージェントに OS を確認すると、macOS 26.6.2（Build 25G83）でした。

起動は Web 版で行い、Windows からのポート転送には Grok Build Desktop を使いました。

![Grok Build のエージェントが仮想 Mac の OS を確認している画面](/images/grok-build-cloud-mac-local-llm/983c5df1ff67ec4c.png)

*エージェントに頼んで `uname -a` と `sw_vers` を実行してもらった画面*

## この記事で試した構成

試した構成では、Windows PC から Grok Build のクラウド上にある仮想 Mac へ接続します。

Windows のアプリが `http://127.0.0.1:8080` を呼ぶと、Grok Build Desktop のポート転送を通って、仮想 Mac の中で動く `llama-server` に届きます。
ここでいうローカル LLM は、手元の Windows ではなく、この仮想 Mac の中で動かすものです。

![Windows PC から Grok Build の仮想 Mac で動くローカル LLM へ接続する構成図](/images/grok-build-cloud-mac-local-llm/e778623327214790.png)

*Windows PC から、Grok Build のクラウド上にある仮想 Mac のローカル LLM を呼ぶ構成*

面白いのは、ローカル LLM が Windows PC の中でも物理 Mac の中でもなく、Grok Build のクラウド上にある仮想 Mac の中で動いている点です。
Windows 側から見ると、ただの `localhost:8080` の OpenAI 互換 API に見えます。

## 仮想 Mac の実測スペック

ローカル LLM を動かす前に、割り当てられた仮想 Mac のスペックを実測しました。

| 項目 | 実測値 |
| --- | --- |
| チップ | Apple M4 Pro（仮想） |
| CPU コア数 | 6 |
| メモリ | 12 GB（`hw.memsize: 12884901888`） |
| ディスク | 117 GiB。モデル導入前の空きは 39 GiB |
| GPU | Apple Paravirtual device（8192 MiB） |
| OS | macOS 26.6.2（Build 25G83） |

割り当てられる構成は変わる可能性があるので、モデルを選ぶ前に `sysctl hw.memsize`、`sysctl hw.ncpu`、`df -h` で実測するのが確実です。
メモリは 12 GB だったので、この範囲に収まるモデルを選びました。

## 12 GB で動かしたモデル

今回は、Qwen3.5-9B の 4 ビット版（Q4_K_M、約 5.68 GB）を使いました。
12 GB のメモリに収まり、`llama-server` で起動して応答を返せました。

「9B」はパラメータ数が約 90 億であることを表します。
4 ビット版は重みを 4 ビットに量子化して小さくした版で、GGUF は llama.cpp で使うモデルのファイル形式です。

## 仮想 Mac での llama.cpp の起動

llama.cpp はローカルで LLM を動かすソフトウェアで、仮想 Mac には Homebrew で入れました。
使ったのは `llama-server` の 1.2.0（build 13368）です。
`llama-server` は、llama.cpp のモデルを HTTP の API として提供するサーバー機能です。

モデルは Hugging Face の `unsloth/Qwen3.5-9B-GGUF` から `Qwen3.5-9B-Q4_K_M.gguf` だけを落とし、`~/models/qwen3.5-9b/` に置きました。
この一連の操作は、仮想 Mac のエージェントにコマンドを頼んで実行しました。

https://huggingface.co/unsloth/Qwen3.5-9B-GGUF

### 起動コマンドと確認

実際に使った起動コマンドは次のとおりです。

```bash
llama-server --model "$HOME/models/qwen3.5-9b/Qwen3.5-9B-Q4_K_M.gguf" \
  --host 127.0.0.1 --port 8080 -c 4096 -np 1 --jinja \
  --reasoning off --chat-template-kwargs '{"enable_thinking":false}' -ngl 999
```

- `--host 127.0.0.1`: 仮想 Mac の中からだけ届くようにする
- `-c 4096`: コンテキスト長（一度に扱える文章の量）を 4096 トークンにする
- `-np 1`: 同時処理を 1 つにする
- `-ngl 999`: GPU に載せられる層をすべて載せる
- `--reasoning off`: 回答前の思考文を出さない

`--chat-template-kwargs '{"enable_thinking":false}'` も、思考を切るために付けています。
この版では非推奨の警告が出ましたが、起動と応答は確認できました。

起動すると `127.0.0.1:8080` で待ち受け、`/health` は `{"status":"ok"}` を返しました。
確認には `curl -s http://127.0.0.1:8080/health` のようなコマンドを使えます。

`/v1/chat/completions` は OpenAI 互換の API です。
OpenAI の API と同じ形式の HTTP API なので、接続先を変えられるツールからなら同じように呼び出せます。

![Grok Build のエージェント画面で Qwen3.5-9B の起動確認と応答テストのコマンドを実行しているところ](/images/grok-build-cloud-mac-local-llm/0181daa9d5d61877.png)

*Grok Build のエージェント画面で、`llama-server` の起動確認と応答テストを実行しているところ*

## Windows からのポート転送

ローカル LLM は仮想 Mac の中の `127.0.0.1` で待ち受けているので、Windows からは直接つながりません。
仮想 Mac には外部から接続できる公開アドレスがなく、通信は外向きが前提だからです。

Windows から使う方法は 2 つあります。
エージェント画面のリモートデスクトップで Mac の画面を操作するか、Grok Build Desktop のポート転送で仮想 Mac のポートを Windows の `localhost` に持ってくるかです。
対話には後者を使いました。

https://docs.grok.com/build/agents-window/cloud-agent/setup

### 転送の手順

公式ドキュメントでは、Agents Window の Forwarded Ports に検出されたポートを、自動または番号指定で転送できると説明されています。
ただし macOS Cloud Agents の機能一覧にポート転送の記載はなく、動くかどうかは実際に試すまで分かりませんでした。

Windows の Grok Build Desktop 3.35.11 で、次の手順を試しました。

1. Agents Window で Cloud Mac のエージェントを開く
2. 右側の「Forwarded Ports」を開く
3. 自動検出は「No Ports Detected」のままだったので、「Port number」に `8080` を入れて「Forward port」を押す
4. 一覧に「Port 8080」が追加され、Windows の `127.0.0.1:8080` が待ち受けになる

これで Windows から `http://127.0.0.1:8080/v1/chat/completions` を呼べます。
たとえば Git Bash からは、次のように送れます。

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"こんにちは。あなたは何というモデルですか。一文で答えてください。"}],"max_tokens":256}'
```

返ってきた応答の本文は、たとえば次のようなものでした。

- 「私はアリババクラウドが最新の大規模言語モデル「Qwen3.5」です。」
- 「私はアリババグループが開発した超大型言語モデル Qwen3.5 です。」

### 転送が不安定だった点

確認した時点では、ポート転送の接続に失敗することもありました。
Grok Build Desktop のログには `No answer within 20 seconds` が繰り返し出ていました。
失敗した要求も、同じ内容を送り直すと成功することがありました。

アプリから使うなら、失敗したら再送する前提が必要です。

## 向く用途と向かない用途

実際に使ってみて、クラウド上の仮想 Mac は、ローカル LLM を一時的に動かす環境としては面白いと思いました。

### 向いている用途

- クラウド上の Mac でローカル LLM を動かす手順を確かめたい
- OpenAI 互換 API を相手に、Windows のツールから呼び出す実験をしたい
- 数日から 1 週間ほど、仮想 Mac にローカル LLM を置いてみたい

### 常設には向かない理由

仮想 Mac は最長 7 日で、スリープするとファイルは残ってもメモリは失われ、プロセスとターミナルは終了します。
`llama-server` が止まったら、エージェントに頼んで起動し直す必要があります。

ポート転送も Grok Build Desktop がそのエージェントにつながっている間だけ使え、応答に失敗することもありました。
ディスクの空きはモデルを置くほど減るので、大きなモデルを置くときは容量も確認が必要です。

常設したいなら、物理マシンや GPU 搭載 PC を用意するほうが確実です。

## まとめ: Windows PC から仮想 Mac のローカル LLM を呼べた

- Grok Build の macOS Cloud Agent を使うと、クラウド上の仮想 Mac にローカル LLM を立てられた
- 仮想 Mac の `127.0.0.1:8080` で動く `llama-server` を、Windows の Grok Build Desktop からポート転送して呼び出せた
- ローカル LLM は Windows ではなく、Grok Build のクラウド上にある仮想 Mac の中で動いている
- ただし最長 7 日、スリープで停止、転送は不安定で、常設のサーバーには向かない
- 常時動かしたいなら、物理マシンや GPU 搭載 PC を用意する

まず試すなら、Grok Build の Web 版か Desktop から macOS の Cloud Agent を起動し、その中で `sysctl hw.memsize` と `sysctl hw.ncpu` を打つところからです。

空き容量を見て、9B クラスの 4 ビット版の GGUF を置き、`llama-server` を `127.0.0.1:8080` で起動します。

そこから Forwarded Ports でポート 8080 を転送すれば、Windows の curl から OpenAI 互換 API を呼び出せます。

## Trellis のこと

Trellis は、福岡でホームページの制作と、AI による業務の自動化に取り組んでいます。
記事は Zenn と、Trellis のサイトのブログの両方に載せています。

https://trellis-grow.com/?utm_source=zenn&utm_medium=referral&utm_campaign=grok-build-cloud-mac-local-llm&utm_content=card
