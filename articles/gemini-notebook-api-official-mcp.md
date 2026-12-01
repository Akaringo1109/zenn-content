---
title: "公開された Gemini Notebook API と公式 MCP でできること・できないことを調べた"
emoji: "📓"
type: "tech"
topics: ["notebooklm", "gemini", "mcp", "api", "ai"]
published: true
published_at: 2026-12-01 09:00
publication_name: "trellis"
---

2026 年 11 月、Gemini Notebook（旧 NotebookLM）に公式の API と MCP サーバーが Public Preview で公開されました。
これまでの自動化は、非公式の MCP や CLI 頼みでした。
仕様を調べ、個人の Google アカウントで実際に呼んで、できることとできないことをまとめました。

ノートブックの作成とソースの追加は、REST の API・MCP・エージェントのどれからでも動きました。
音声解説（Audio Overview）の生成、質問、削除は、まだ公式にはありません。

**この記事で分かること**

- 公式の API と MCP で出来ること・出来ないこと（非公式ツールとの比較表）
- gcloud を入れずに、Personal モードの OAuth クライアントで使えるようにする手順と画面
- REST の API、MCP、OpenCode から呼んだときのコードと実際の出力

有料の NotebookLM Enterprise（Google Cloud）の API は扱いません。

:::message
2026 年 11 月 30 日に、Windows 11 で、個人の Google アカウント（Google AI Pro）で試した結果です。
Python 3.14 と google-auth-oauthlib・requests、OpenCode 1.19.5 を使いました。
Public Preview なので、仕様は変わりえます。
:::

## Gemini Notebook API と公式 MCP とは

Gemini Notebook は、渡した資料（ソース）をもとに要約や質疑をしてくれる Google の AI ノートです。
製品そのものの説明は前の記事に書いたので、ここでは新しく出た API と MCP を紹介します。

https://zenn.dev/trellis/articles/gemini-notebook-scheduled-actions

公式ドキュメントは、API を次の 1 文で説明しています。

> The Gemini Notebook API is a REST interface for programmatically creating and managing notebooks and sources in Gemini Notebook.
> （Gemini Notebook API は、Gemini Notebook のノートブックとソースを、プログラムから作って管理するための REST のインターフェースです）

https://developers.google.com/notebook/docs

![Gemini Notebook API の公式ドキュメントのトップ。Public Preview の表示と、個人の Google アカウントだけで使えるという注意書き](/images/gemini-notebook-api-official-mcp/48e780471a5f15d6.png)

*公式ドキュメントのトップ（2026-11-30 に撮影）*

API と一緒に、Google がホストする MCP サーバー（`https://notebook.googleapis.com/mcp`）も出ています。
MCP は、AI のエージェントに外部の道具を使わせるための共通の規格です。

エージェントに登録すると、ノートブックの作成やソースの追加を、エージェントが自分で呼べるようになります。

https://developers.google.com/notebook/docs/mcp

### 公開の時期と、あとから足された機能

公開日を書いた告知は、公式のドキュメントにも、Gemini Notebook の公式の X のアカウントにも見当たりませんでした。
Google Cloud のコンソールの API のページには「プロダクトの最終更新: 2026/11/03」とあります。

![Google Cloud のコンソールの Gemini Notebook API のページ。有効にするボタンと、プロダクトの最終更新が 2026/11/03 という表示に赤枠](/images/gemini-notebook-api-official-mcp/1c331dcdb3120e83.png)

*コンソールの API のページ（2026-11-30 に撮影）*

X で探すと、11 月 5 日にはドキュメントへのリンクを貼る投稿が出ていました。
同じ日（米国時間）に、Gemini Notebook の PM の Seth Ladd 氏が、API を試した人への返信でこう書いています。

> Hi, PM from Notebook here. Thanks for checking out the preview of our in development API!
> （Notebook の PM です。開発中の API のプレビューを試してくれてありがとう！）

https://x.com/sethladd/status/2118437428398862713

11 月 20 日（米国時間）には、PDF や画像などのファイルのアップロードが足されました。
こちらは Seth Ladd 氏が X で告知しています。

> You can now save files into @Gemini_Notebook via our public preview API.
> （公開プレビューの API で、Gemini Notebook にファイルを保存できるようになりました）

https://x.com/sethladd/status/2123860576678166789

公開のあとにも機能が足されているので、この記事の表もいずれ古くなります。

### 比べる相手は非公式の notebooklm-mcp-cli

公式の API が出る前から、有志が作った NotebookLM の MCP と CLI がありました。
私が使っているのは notebooklm-mcp-cli（コマンドは `nlm`）です。
ブラウザの cookie を使い、Web 版の画面が裏で呼んでいる内部の API を呼びます。

README の注意書きにも、そう書かれています。

> This MCP and CLI use internal APIs that:
>
> - Are undocumented and may change without notice
> - Require cookie extraction from your browser (I have a tool for that!)
> - May not be aligned with Google's Terms of Service
>
> （この MCP と CLI は内部の API を使っています。文書化されておらず、予告なく変わることがあります。ブラウザから cookie を取り出す必要があります（そのための道具も用意しています）。Google の利用規約に沿わない可能性があります）

https://github.com/jacob-bd/gemini-notebook-mcp-cli

リポジトリの名前は、改名に合わせて gemini-notebook-mcp-cli に変わっています。
この道具で毎日のポッドキャストを作っている仕組みは、前に書きました。

https://zenn.dev/trellis/articles/notebooklm-auto-podcast-daily-news

予告なく変わる内部の API に頼らずに済む部分がどこまであるかを、操作ごとに比べます。

## 公式と非公式で出来ることの比較

ノートブックへの操作を 3 つに分けると、公式で使えるのは①の「作る・入れる・見る」だけでした。
②は、ソースをもとに答えや音声解説を生成する操作です。

![公式と非公式で使える操作の対比。① 作る・入れる・見るは公式も非公式も使える。② ソースから作る（質問・音声解説などの生成）と ③ 消す（削除）は非公式だけ](/images/gemini-notebook-api-official-mcp/c1992ee5cc65e2af.png)

操作ごとに並べると、次のとおりです。

| 操作 | 公式 API | 公式 MCP | 非公式（CLI の `nlm`） |
| --- | --- | --- | --- |
| ノートブックの作成・取得・一覧・名前の変更 | ○ | ○ | ○ |
| ソースの追加（Web ページ・YouTube・テキスト・Markdown） | ○ | ○ | ○ |
| ファイルのアップロード（PDF・Office の文書・音声・画像など） | ○ | × | ○ |
| ソースの状態の確認 | ○ | ○ | ○ |
| Google ドライブの URL をソースにする | ×（ロードマップ） | × | ○ |
| ノートブックとソースの削除 | ×（ロードマップ） | × | ○ |
| ノートブックへの質問 | ×（ロードマップの「情報の取り出し」が近い） | × | ○ |
| 音声解説などの生成 | ×（ロードマップの「artifact の生成」） | × | ○ |
| Web から資料を探して入れるリサーチ | 記載なし | 記載なし | ○ |
| 認証 | OAuth 2.0 | OAuth 2.0 | ブラウザの cookie |

非公式の欄は、README の機能の表と、私が自動化で使っている CLI のコマンドから書いています。
同じパッケージの MCP のツールが、CLI のコマンドと 1 対 1 かは確かめていません。

公式 MCP のツールは 7 個で、REST の API のメソッドにそのまま対応しています。

![公式 MCP のツールの一覧。create_notebook・get_notebook・list_notebooks・update_notebook・create_source・get_source・list_sources の 7 個と、ファイルのアップロードは MCP のツールに無いという注記](/images/gemini-notebook-api-official-mcp/a4142c3f7edd3e79.png)

*公式 MCP のツールの一覧（2026-11-30 に撮影）*

表の下の注記のとおり、ファイルのアップロードだけは MCP のツールがありません。
PDF などを入れたいときは、REST の `UploadSource` を呼びます。

## 個人のアカウントで使えるようにするまで

### 始める前にそろえるもの

- 個人の Google アカウント。Gemini Notebook の画面に一度ログインしておく（一度も開いていないと、ノートブックの作成が `404 NOT_FOUND` になる）
- Python と、`pip install google-auth-oauthlib requests`
- 同意の画面を開くブラウザ

### gcloud を使わず、Personal モードの OAuth クライアントを作る

公式の API は、Google の API によくある API キーでは使えません。

> The API doesn't accept API keys.
> （この API は API キーを受け付けません）

https://developers.google.com/notebook/docs/authentication

認証は OAuth 2.0 だけで、ドキュメントには 2 つの道が書かれています。

- **gcloud で取ったトークンを使う。** クイックスタートの方法です。gcloud（Google Cloud の CLI）を入れ、notebook のスコープを付けてログインします。
- **自分で OAuth クライアントを作る。** Google Cloud のコンソールで、クライアント ID を作ります。

今回は後者にしました。
試した PC に gcloud が入っておらず、Python の認証のライブラリはあったからです。
リフレッシュトークン（アクセストークンを取り直すためのトークン）を受け取れるので、1 時間で切れるアクセストークンを自分で更新できます。

OAuth クライアントは、Google Auth Platform の「Personal モード」で作るのが一番楽でした。
自分だけが使うアプリのための種類です。

入口（`https://console.cloud.google.com/auth/overview/personal`）の 1 画面で、プロジェクトとクライアントがまとめて出来ます。

![Personal モードのオンボーディングの画面。自分のみが使用できる、検証が不要な OAuth クライアントが作成されるという説明と、このクライアントを AI 搭載エージェントに使用するのチェックに赤枠](/images/gemini-notebook-api-official-mcp/9818cb68e612a371.png)

*Personal モードの入口（2026-11-30 に撮影）*

アプリケーションの種類は「デスクトップ アプリ」にしました。
「このクライアントを AI 搭載エージェントに使用する」には、ヘルプに次のように書かれていたのでチェックを入れました。

> このクライアントを、ユーザーに代わってアクションを実行する AI エージェントとして指定します。クライアントが Google MCP ツールを使用する場合は、こちらを選択してください。

チェックを入れたクライアントでも、REST の API と MCP の両方が通りました。
作ったら JSON をダウンロードし、`%USERPROFILE%\.config\gemini-notebook-api\client_secret.json` に置きます。

出来たプロジェクトでは、API はまだ有効になっていません。
コンソールで「Gemini Notebook API」を検索し、「有効にする」を押します。
請求先のアカウント（課金の設定）は付けていませんが、そのまま動きました。

:::message alert
`client_secret.json` と、次に作る `token.json`（リフレッシュトークンが入る）は、パスワードと同じように扱います。
リポジトリに入れたり、人に渡したりしないでください。
:::

### 最初の 1 回だけブラウザで同意する

同意を取るスクリプトは次のとおりです。
`google-auth-oauthlib` の `InstalledAppFlow` が、手元に一時的なサーバーを立てて同意の結果を受け取ります。

```python
from pathlib import Path
from google_auth_oauthlib.flow import InstalledAppFlow

SCOPES = ["https://www.googleapis.com/auth/notebook"]
SECRETS = Path.home() / ".config" / "gemini-notebook-api"

flow = InstalledAppFlow.from_client_secrets_file(str(SECRETS / "client_secret.json"), SCOPES)
creds = flow.run_local_server(
    host="127.0.0.1", port=8766,
    open_browser=False,  # 表示された URL を、使いたいアカウントのブラウザで開く
    authorization_prompt_message="AUTH_URL {url}",
    access_type="offline", prompt="consent",
)
(SECRETS / "token.json").write_text(creds.to_json(), encoding="utf-8")
print("saved token.json")
print("access token expiry (UTC):", creds.expiry)
print("refresh token:", "あり" if creds.refresh_token else "なし")
```

`open_browser=False` にしたのは、個人のアカウントでログインしているブラウザで開きたかったからです。
既定のブラウザで良ければ、この行を消すと自動で開きます。

URL を開いてアカウントを選ぶと、すぐ同意の画面になりました。
Personal モードでは、「このアプリは Google で確認されていません」の警告は出ません。

![同意の画面。personal-mode-app が Google アカウントへのアクセスを求めていて、渡す権限は「Google 全体での、すべてのノートブックとノートブック ソースの参照、編集、作成、削除」](/images/gemini-notebook-api-official-mcp/0123acafe2105bc8.png)

*同意の画面（メールアドレスは伏せています）*

権限の説明には「削除」まで入っていますが、いまの API に削除のメソッドはありません。
同意すると、スクリプトはこう出しました。

```text
saved token.json
access token expiry (UTC): 2026-11-30 09:09:00
refresh token: あり
```

アクセストークンの期限は、取った時刻のちょうど 1 時間後でした。
ここまでの流れを図にすると、次のようになります。

![認証の流れ。準備（1 回だけ・コンソール）で Personal モードのプロジェクトと OAuth クライアントを作って API を有効にし、最初の 1 回だけブラウザで同意してアクセストークンとリフレッシュトークンを受け取り、毎回はアクセストークンで API と MCP を呼び、切れたらリフレッシュトークンで取り直す](/images/gemini-notebook-api-official-mcp/e18197d370163521.png)

### 「外部」で作るとどうなるか

最初は、Personal モードを知らずに、同意画面の対象を「外部」にして作りました。
こちらは手間が増えます。

- アプリは「テスト中」の状態で始まり、使えるのはテストユーザーに足したアカウントだけです。
- データアクセスの画面で、notebook のスコープを手で足します。足したスコープは「機密性の高いスコープ」に分類されました。
- 同意のときに「このアプリは Google で確認されていません」と出て、「続行」を押して進みます。
- テスト中のアプリの認可は、7 日で切れます。

![データアクセスの画面。notebook のスコープが機密性の高いスコープに入っている](/images/gemini-notebook-api-official-mcp/da926959c87229c1.png)

*「外部」で作ったときのデータアクセスの画面（2026-11-30 に撮影）*

7 日で切れることは、Google Cloud のヘルプに書かれています。

> Authorizations by a test user will expire seven days from the time of consent.
> （テストユーザーの認可は、同意した時点から 7 日で切れます）

同じページに、Personal モードはアプリの確認が要らず、この 7 日の期限も受けないと書かれています。

> Personal mode apps do not require OAuth app verification
> （Personal モードのアプリには、OAuth のアプリの確認が要りません）

https://support.google.com/cloud/answer/15549945

自分だけで使うなら、Personal モードを選ぶのが良さそうです。
ただし、認可できるのはプロジェクトを作ったアカウントだけで、あとから「外部」や「内部」には変えられません。

## REST の API でノートブックを作ってソースを入れる

自動化で一番使うのは、ノートブックにソースを入れる部分です。
ノートブックを作り、Web ページ・Markdown・PNG の画像をソースにして、使える状態になるまで待つスクリプトを流しました。
わざと Google ドキュメントの URL も渡しています。

要の部分は次のとおりです（全体は下の折りたたみ）。

```python
# ノートブックを作る
ok, nb = call("POST", "/v1/notebooks", json={"display_name": "Gemini Notebook API の検証"})
NB = nb["name"]  # notebooks/<notebook_id>

# Web ページをソースにする（中身は API の側が取りに行く）
ok, s = call("POST", f"/v1/{NB}/sources", json={
    "display_name": "Gemini Notebook API のドキュメント",
    "web_content": {"url": "https://developers.google.com/notebook/docs"},
})

# ファイルをアップロードする（単純アップロード）
ok, s = call(
    "POST",
    f"/upload/v1/{NB}/sources:upload?uploadType=media&source.displayName={quote('ドキュメントのトップの画面')}",
    headers={"Content-Type": "image/png"},
    data=Path("docs-top.png").read_bytes(),
)
```

`call` は、トークンを付けて呼び、HTTP の状態とエラーの文を出すだけの関数です。
流した結果は次のとおりです。

```text
POST /v1/notebooks -> 200
POST /v1/notebooks/<notebook_id>/sources -> 200
POST /v1/notebooks/<notebook_id>/sources -> 200
POST /upload/v1/notebooks/<notebook_id>/sources:upload -> 200
POST /v1/notebooks/<notebook_id>/sources -> 400
  error: web_content.url: Google Drive and Google Docs URLs are not supported as sources.
GET /v1/notebooks/<notebook_id>/sources -> 200
  ACTIVE 11.4 秒  Gemini Notebook API のドキュメント
  ACTIVE  9.2 秒  試したメモ（Markdown）
  ACTIVE  6.0 秒  ドキュメントのトップの画面
```

ソースの取り込みは非同期で、足した直後は `PROCESSING` の状態です。
3 秒おきに `ListSources` で見たところ、最初に見た時点で 3 つとも `ACTIVE`（使える状態）になっていました。
秒数は足してから `ACTIVE` を見るまでの時間で、見る間隔の分だけ多めに出ています。

Google ドキュメントの URL は、ドキュメントのとおり 400 で弾かれました。
ほかに気づいたことは 2 つです。

- 自分の OAuth クライアントのトークンなら、`x-goog-user-project` のヘッダーは要りませんでした。ドキュメントで要るとされているのは、gcloud のトークン（ADC）を使うときです。
- ドキュメントの例どおりに `display_name` と snake_case で送ると、応答は `displayName` と camelCase で返りました。

:::details REST の API を呼んだスクリプトの全体
```python
"""Gemini Notebook API（REST）で、ノートブックを作ってソースを入れ、使える状態になるまで待つ。

前提: pip install google-auth-oauthlib requests
      同意のスクリプトで token.json を作ってあること。docs-top.png を同じフォルダに置くこと。
"""
import os
import sys
import time
from pathlib import Path
from urllib.parse import quote

import requests
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials

SCOPES = ["https://www.googleapis.com/auth/notebook"]
TOKEN = Path(os.environ.get("GNB_TOKEN", Path.home() / ".config" / "gemini-notebook-api" / "token.json"))
API = "https://notebook.googleapis.com"

creds = Credentials.from_authorized_user_file(str(TOKEN), SCOPES)
if not creds.valid:
    creds.refresh(Request())  # 切れていればリフレッシュトークンで取り直す
    TOKEN.write_text(creds.to_json(), encoding="utf-8")


def call(method, path, **kw):
    headers = {"Authorization": f"Bearer {creds.token}", **kw.pop("headers", {})}
    r = requests.request(method, API + path, headers=headers, timeout=60, **kw)
    body = r.json() if r.content else {}
    print(f"{method} {path.split('?')[0]} -> {r.status_code}")
    if not r.ok:
        print("  error:", body.get("error", {}).get("message"))
    return r.ok, body


# 1. ノートブックを作る
ok, nb = call("POST", "/v1/notebooks", json={"display_name": "Gemini Notebook API の検証"})
if not ok:
    sys.exit(1)
NB = nb["name"]

# 2. ソースを入れる（Web ページ・Markdown・ファイル）
added = {}  # ソースの名前 → 足した時刻
ok, s = call("POST", f"/v1/{NB}/sources", json={
    "display_name": "Gemini Notebook API のドキュメント",
    "web_content": {"url": "https://developers.google.com/notebook/docs"},
})
if ok:
    added[s["name"]] = time.time()

ok, s = call("POST", f"/v1/{NB}/sources", json={
    "display_name": "試したメモ（Markdown）",
    "mime_type": "text/markdown",
    "text_content": {"content": "# Gemini Notebook API を試したメモ\n\n"
                                "- ノートブックの作成とソースの追加ができる\n"
                                "- 音声解説の生成・質問・削除はまだ無い\n"},
})
if ok:
    added[s["name"]] = time.time()

ok, s = call(
    "POST",
    f"/upload/v1/{NB}/sources:upload?uploadType=media&source.displayName={quote('ドキュメントのトップの画面')}",
    headers={"Content-Type": "image/png"},
    data=Path("docs-top.png").read_bytes(),
)
if ok:
    added[s["source"]["name"]] = time.time()  # アップロードの応答は source の下に入る

# 3. Google ドキュメントの URL は弾かれる
call("POST", f"/v1/{NB}/sources", json={
    "web_content": {"url": "https://docs.google.com/document/d/0000000000/edit"},
})

# 4. ListSources でまとめて状態を見る（GetSource を 1 件ずつ呼ぶより回数が少なく、レート制限に当たりにくい）
pending = dict(added)
deadline = time.time() + 180
while pending and time.time() < deadline:
    time.sleep(3)
    ok, body = call("GET", f"/v1/{NB}/sources")
    for src in body.get("sources", []) if ok else []:
        if src["name"] in pending and src["state"] in ("ACTIVE", "FAILED"):
            took = time.time() - pending.pop(src["name"])
            print(f"  {src['state']:<6} {took:4.1f} 秒  {src['displayName']}", src.get("error", ""))
if pending:
    print("  180 秒たっても終わらなかったソース:", len(pending))
```

`GNB_TOKEN` を指定すると、別の `token.json` を使えます。
:::

### Gemini Notebook の画面で見ると

API で足したソースは、Gemini Notebook の画面にそのまま並びました。
アイコンで、Web ページ・画像・Markdown の違いも分かります。

![Gemini Notebook の画面の Sources のタブ。API と MCP で足した 4 件のソース（Gemini Notebook API のドキュメント、MCP のドキュメント、ドキュメントのトップの画面、試したメモ）が並ぶ](/images/gemini-notebook-api-official-mcp/fe58b447fa8ec85c.png)

*API と MCP で足したソースが並んだノートブック（最初に試したとき。2026-11-30 に撮影）*

チャットのタブを開くと、入れたソースから要約がもう出来ていました。

![Gemini Notebook のチャットのタブ。4 件のソースから作った要約が表示されている](/images/gemini-notebook-api-official-mcp/f6bdf27cc9fab0a6.png)

公式の API の範囲では、ここから音声解説を作るのは人が画面の Studio から行います。

## 公式 MCP を呼ぶ

### MCP の中身を JSON-RPC で見る

エージェントは MCP のサーバーに JSON-RPC（呼ぶメソッドの名前と引数を JSON で送る形式）で頼みます。
先にスクリプトから直接呼んでおくと、エージェントで失敗したときに、トークンの問題かエージェントの問題かを切り分けられます。

ドキュメントの例と同じく、最初のあいさつに当たる `initialize` を送らずに `tools/list` と `tools/call` を直接送りました。
どちらも通り、応答は SSE（サーバーから少しずつ送る形式）ではなく、普通の JSON（`application/json`）で返りました。

呼ぶ部分は次のとおりです。

```python
def rpc(method, params, tool=None):
    headers = {
        "Authorization": f"Bearer {creds.token}",
        "Content-Type": "application/json",
        "Accept": "application/json, text/event-stream",
        "MCP-Protocol-Version": "2026-07-28",
        "Mcp-Method": method,
    }
    if tool:
        headers["Mcp-Name"] = tool
    params["_meta"] = {"io.modelcontextprotocol/protocolVersion": "2026-07-28"}
    r = requests.post("https://notebook.googleapis.com/mcp", headers=headers, timeout=60,
                      json={"jsonrpc": "2.0", "id": next(ids), "method": method, "params": params})
    ...
```

ツールの一覧を取り、MCP からノートブックを作ってソースを 1 つ足し、`ACTIVE` になるまで見ました。

```text
tools/list (application/json)
  create_notebook: Creates a new notebook to serve as a persistent knowledge base and context works
  get_notebook: Gets metadata and details of a specific notebook by its resource name.
  list_notebooks: Lists all notebooks accessible to the authenticated user, including owned notebo
  update_notebook: Updates properties of an existing notebook (such as display name). Use the updat
  create_source: Ingests a new source into a notebook from web URLs or text content to add to the
  get_source: Gets details, metadata, and processing state of a specific source by its resourc
  list_sources: Lists all sources contained in a specific notebook.
create_notebook -> 公式 MCP の検証
create_source -> MCP のドキュメント PROCESSING
get_source -> ACTIVE（5 秒）
list_sources -> ['MCP のドキュメント']
```

ツールの説明の文はドキュメントの表より長く、エージェント向けに書かれていました（表示は 80 字で切っています）。

:::details MCP を呼んだスクリプトの全体
```python
"""公式 MCP（https://notebook.googleapis.com/mcp）を JSON-RPC で直接呼ぶ。

tools/list → create_notebook → create_source → get_source（ACTIVE まで）→ list_sources
前提は REST のスクリプトと同じ（token.json）。
"""
import itertools
import os
import sys
import time
from pathlib import Path

import requests
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials

SCOPES = ["https://www.googleapis.com/auth/notebook"]
TOKEN = Path(os.environ.get("GNB_TOKEN", Path.home() / ".config" / "gemini-notebook-api" / "token.json"))
MCP = "https://notebook.googleapis.com/mcp"
PROTO = "2026-07-28"
ids = itertools.count(1)

creds = Credentials.from_authorized_user_file(str(TOKEN), SCOPES)
if not creds.valid:
    creds.refresh(Request())
    TOKEN.write_text(creds.to_json(), encoding="utf-8")


def rpc(method, params, tool=None):
    headers = {
        "Authorization": f"Bearer {creds.token}",
        "Content-Type": "application/json",
        "Accept": "application/json, text/event-stream",
        "MCP-Protocol-Version": PROTO,
        "Mcp-Method": method,
    }
    if tool:
        headers["Mcp-Name"] = tool
    params["_meta"] = {"io.modelcontextprotocol/protocolVersion": PROTO}
    r = requests.post(MCP, headers=headers, timeout=60,
                      json={"jsonrpc": "2.0", "id": next(ids), "method": method, "params": params})
    body = r.json() if r.content else {}
    if not r.ok or "error" in body or body.get("result", {}).get("isError"):
        sys.exit(f"{tool or method} が失敗: HTTP {r.status_code} {body}")
    return r.headers.get("Content-Type", "").split(";")[0], body["result"]


def call(tool, args):
    _, result = rpc("tools/call", {"name": tool, "arguments": args}, tool)
    return result.get("structuredContent", {})


ctype, result = rpc("tools/list", {})
print(f"tools/list ({ctype})")
for t in result["tools"]:
    print(f"  {t['name']}: {t['description'].splitlines()[0][:80]}")

nb = call("create_notebook", {"notebook": {"displayName": "公式 MCP の検証"}})
print("create_notebook ->", nb["displayName"])

src = call("create_source", {
    "parent": nb["name"],
    "source": {"displayName": "MCP のドキュメント",
               "webContent": {"url": "https://developers.google.com/notebook/docs/mcp"}},
})
print("create_source ->", src["displayName"], src["state"])

start = time.time()
while time.time() - start < 120:
    time.sleep(3)
    state = call("get_source", {"name": src["name"]})["state"]
    print(f"get_source -> {state}（{time.time() - start:.0f} 秒）")
    if state in ("ACTIVE", "FAILED"):
        break

names = [s["displayName"] for s in call("list_sources", {"parent": nb["name"]}).get("sources", [])]
print("list_sources ->", names)
```
:::

### OpenCode に登録して頼む

次に、AI のエージェントの OpenCode に登録しました。
OpenCode はターミナルで動くオープンソースのコーディングエージェントです。

https://opencode.ai

公式の例は Claude Code と Cursor ですが、ヘッダーを付けられるリモートの MCP に対応したエージェントなら同じように使えます。

作業フォルダに置いた `opencode.json` は次のとおりです。
OpenCode 1.19.5 の書き方です。新しいバージョンのドキュメントは書き方が違うので、使うバージョンに合わせてください。

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "gemini-notebook": {
      "type": "remote",
      "url": "https://notebook.googleapis.com/mcp",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:GNB_ACCESS_TOKEN}"
      }
    }
  }
}
```

トークンは設定に直接書かず、`{env:...}` で環境変数から読ませました。
`oauth: false` は、OpenCode が自分で OAuth を始めようとするのを止める設定です。

環境変数には `token.json` から取り直したアクセストークンを入れます。

```python
# get_token.py: token.json から使えるアクセストークンを出す
from pathlib import Path
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials

p = Path.home() / ".config" / "gemini-notebook-api" / "token.json"
c = Credentials.from_authorized_user_file(str(p), ["https://www.googleapis.com/auth/notebook"])
c.refresh(Request())
p.write_text(c.to_json(), encoding="utf-8")
print(c.token)
```

```powershell
$env:GNB_ACCESS_TOKEN = python get_token.py
opencode run --model opencode-go/deepseek-v4.1-flash "MCP の gemini-notebook を使って、ノートブック notebooks/<notebook_id> に https://developers.google.com/notebook/docs/quickstart をソースとして追加して、ACTIVE になるまで確かめて"
```

OpenCode は `create_source` でソースを足し、`get_source` で状態を 2 回見て、`list_sources` で一覧を返しました。

![OpenCode の出力。gemini-notebook_create_source、gemini-notebook_get_source を 2 回、gemini-notebook_list_sources を呼び、ACTIVE を確かめたあとに 5 件のソースの表示名を並べている](/images/gemini-notebook-api-official-mcp/4c8b892f1d84a750.png)

*OpenCode から公式 MCP を使った画面（ノートブックとソースの ID は伏せています）*

実際の依頼文には「表示名は『クイックスタート』に」「ほかのノートブックは一覧に出さない」も足しました。
`list_notebooks` を呼ばれると、自分のノートブックの名前が全部並ぶからです。
ただし依頼文で頼んでも、ツールの権限が狭まるわけではありません。

## トークンの期限と、使えないアカウント

アクセストークンが本当に 1 時間で切れるかを、取ってから 1 時間 1 分後に同じトークンで呼んで確かめました。
`401 UNAUTHENTICATED` が返り、リフレッシュトークンで取り直したトークンでは通りました。

```text
17:43:38 1 時間前に取ったアクセストークンで ListNotebooks
HTTP 401
{
  "code": 401,
  "status": "UNAUTHENTICATED",
  "message": "Request had invalid authentication credentials. Expected OAuth 2 access token, login cookie or other valid authentication credential. ..."
}

17:43:40 リフレッシュトークンで取り直した。新しい期限 (UTC): 2026-11-30 09:43:39
HTTP 200
```

試したことと、ドキュメントに書かれていることを合わせると、気をつけるのは次の 4 つです。

- **アクセストークンは 1 時間で切れる。** MCP の設定のヘッダーに入れたトークンも同じです。切れたら `get_token.py` で取り直し、エージェントを起動し直します。
- **Google Workspace のアカウントは使えない。** 会社や学校のアカウントでは `403 PERMISSION_DENIED`（理由は `WORKSPACE_ACCOUNT_NOT_SUPPORTED`）になると、ドキュメントにあります。今回は個人のアカウントだけで試しました。
- **gcloud のトークンを使うなら、スコープとヘッダーに気をつける。** いつもの `gcloud auth print-access-token` では notebook のスコープが入らず、`x-goog-user-project` のヘッダーも要ります。
- **「外部」でテスト中のアプリは、7 日ごとに同意し直す。** 無人で回し続けるなら、Personal モードで作ります。

## 公式に足りない機能と、ロードマップ

足りない機能は、ドキュメントのロードマップに 5 つ並んでいます。

![Gemini Notebook API のロードマップのページ。予定の機能が 5 つ並び、参考情報で変わりうるという注記がある](/images/gemini-notebook-api-official-mcp/206c93f81c40e26e.png)

*ロードマップ（2026-11-30 に撮影）*

- Google Workspace のアカウントへの対応（Supporting Google Workspace accounts）
- ノートブックとソースの削除（Supporting deleting notebooks and sources）
- Google ドライブの URL をソースにする（Supporting adding Drive URLs as sources）
- ノートブックからの情報の取り出し（Retrieving information from a notebook）
- artifact の生成（Generating artifacts）

日付はどれにもありません。
ページの下には「参考情報で、変わることがある（for informational purposes only and is subject to change）」とあります。

https://developers.google.com/notebook/docs/roadmap

音声解説（Audio Overview）という名前は、ロードマップに出てきません。
Studio で作る音声解説やスライドは「artifact の生成」に入る、と私は読んでいます。
質問に近いのは「情報の取り出し」ですが、チャットと同じものかは書かれていません。

非公式の道具がこれらを出来るのは、Web 版の画面と同じ内部の API を cookie で呼んでいるからです。
公式は、OAuth で認証でき、仕様がドキュメントに書かれている代わりに、まだ基本の操作だけを出した段階です。

## 用途ごとの使い分け

いまの公式の API と MCP が受け持てるのは、AI のエージェントが集めた資料をノートブックに入れるところまでです。

![使い分けの流れ。AI のエージェントが調べた資料を集めて Markdown にまとめ、公式 MCP がノートブックを作ってソースを入れて状態を確かめ、ノートブックにソースがたまり、人が Gemini Notebook の画面で音声解説を作って聴く・質問する](/images/gemini-notebook-api-official-mcp/094ab942d5469215.png)

用途ごとに分けると、次のようになります。

- **エージェントが調べた結果を、ノートブックに貯める。** 公式 MCP で足ります。音声解説を作って聴くのは、人が画面で行います。
- **PDF などの資料をまとめて入れる。** 公式 API の `UploadSource` を使います（MCP には無い）。
- **音声解説の生成、質問、削除まで自動で回す。** 公式にはまだ無いので、非公式の道具が要ります。
- **ソースを入れるのは公式、音声解説の生成は非公式に分ける。** 入れる処理が公式の仕様に乗る利点はあります。ただ非公式のログイン（cookie）も残るので、認証を 2 通り保つことになります。

毎日ソースを足す自動化では、ソースの数の上限にも気をつけます。
上限はプランごとに 1 ノートブックあたり 50〜600 件（Free は 50 件）で、削除の API はまだありません。
Web ページは 1 URL が 1 ソースになるので、1 日分を 1 つの Markdown にまとめて入れるほうが長く持ちます。

:::details 料金とレート制限（公式ドキュメントより）
Public Preview の間は無料です。

| 対象 | 上限 |
| --- | --- |
| 読み取り（GetNotebook・ListNotebooks・GetSource・ListSources） | 1 プロジェクトで 1 分に 100 回 |
| 書き込み（CreateNotebook・UpdateNotebook・CreateSource・UploadSource） | 1 プロジェクトで 1 分に 100 回 |
| CreateSource | 1 ユーザーで 1 分に 20 回 |
| UploadSource | 1 ユーザーで 1 分に 20 回 |
| そのほか | 1 ユーザー・1 メソッドで 1 分に 60 回 |

| プラン | ノートブックの数（1 ユーザー） | ソースの数（1 ノートブック） |
| --- | --- | --- |
| Free | 100 | 50 |
| Plus | 200 | 100 |
| Pro | 500 | 300 |
| Ultra | 500 | 600 |

超えると `429 RESOURCE_EXHAUSTED` が返ります。

https://developers.google.com/notebook/docs/rate-limits
:::

私の毎日のポッドキャストは、音声解説を作るところが肝です。
公式には音声解説の生成がまだ無いので、いまは非公式の `nlm` のまま使い続けます。
ロードマップの「artifact の生成」が出たら、置き換えを試します。

## まとめ: 公式で出来るのは、ノートブックにソースを入れるところまで

- Gemini Notebook API と公式 MCP は、2026 年 11 月に Public Preview で公開された。無料で、個人の Google アカウントだけで使える。
- ノートブックの作成とソースの追加は、REST・MCP・エージェントのどれからでも動いた。小さなソースは 10 秒前後で使える状態になった。
- 音声解説の生成、質問、削除はまだ無い。ロードマップの「artifact の生成」「情報の取り出し」「削除」が近く、時期は書かれていない。
- 自分だけで使うなら、Personal モードの OAuth クライアントが楽。gcloud が要らず、確認の画面も 7 日の期限も無い。アクセストークンは 1 時間で切れるので、リフレッシュトークンで取り直す。

試すなら、まず Personal モードでクライアントを作り、エージェントに公式 MCP を足して、調べ物の結果をノートブックに入れるところからが手軽です。

## Trellis のこと

Trellis は、福岡でホームページの制作と、AI による業務の自動化に取り組んでいます。
記事は Zenn と、Trellis のサイトのブログの両方に載せています。

https://trellis-grow.com/?utm_source=zenn&utm_medium=referral&utm_campaign=gemini-notebook-api-official-mcp&utm_content=card
