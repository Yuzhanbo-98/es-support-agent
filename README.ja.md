# es-support-agent

[简体中文](README.zh-CN.md) · [English](README.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Português](README.pt.md)

[![Live demo](https://img.shields.io/badge/live%20demo-online-46E3B7?logo=render&logoColor=white)](https://es-support-agent.onrender.com) [![Tests](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml) [![GitHub stars](https://img.shields.io/github/stars/Yuzhanbo-98/es-support-agent?logo=github)](https://github.com/Yuzhanbo-98/es-support-agent/stargazers) [![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](requirements.txt)

**中国の越境 EC 出店者向け、[Shopify](https://www.shopify.com) ストアのスペイン語 AI カスタマーサポート Agent。**

> 実際の Shopify 開発ストアで評価：手書きの 32 ケースで合格率 **99%**（95/96）。注文に関する質問（照会、返品、返金、キャンセル）は **7/7**、Shopify Inbox 標準の AI は 1/7。

> 姉妹プロジェクト：[ShopLens](https://github.com/Yuzhanbo-98/shoplens-data-agent)。同じストアのオーナー向けのデータ分析 Agent です。

> この翻訳は AI の支援で作成しました。内容に食い違いがある場合は[英語版](README.md)を正とします。

Shopify で、スペインや中南米のスペイン語圏の顧客に販売している中国の出店者向けの AI サポート Agent です。顧客はスペイン語（どの地域の変種でも、英語混じりでも可）でチャットします。Agent は**ストアのリアルタイムデータ**（商品、サイズ、在庫、配送、ポリシー、注文状況）にもとづいて回答します。返金やキャンセルを自分で実行することはありません。そうした依頼はチケットになり、出店者が**中国語の管理画面**で承認すると、顧客にはスペイン語で通知が届きます。

すべて手書きです。LangChain などの Agent フレームワークも、ベンダーの SDK も使っていません。モデルは `httpx` による素の HTTP 呼び出しで、OpenAI 互換 API と Anthropic API の両方に対応した小さなアダプタを通して呼ぶため、設定を変えるだけでモデルを切り替えられます。

## ライブデモ

| | リンク | アクセス |
|---|---|---|
| **Agent を試す**（スペイン語でチャット） | [es-support-agent.onrender.com](https://es-support-agent.onrender.com) | 公開。無料ホスティングはアイドル時にスリープするため、最初の返信まで約 50 秒かかることがあります |
| **Agent が対応している Shopify ストア**：*Lumi Shiba Club*、柴犬グッズの店（ぬいぐるみ、犬用品、トートバッグ、ピンバッジ） | [lumi-es-test.myshopify.com](https://lumi-es-test.myshopify.com) | 開発ストアでパスワード保護あり。パスワードは私にお問い合わせください |
| 出店者向け管理画面（中国語） | デモホストの `/admin` | パスワード保護あり |

試してみてください：*"¿Qué talla de collar le va a un shiba adulto?"* または *"¿Dónde está mi pedido #1001? Mi email es lucia@example.com"*

> **デモ動画：** _近日公開_

## 結果

実際の Shopify 開発ストアで、手書きの 32 ケースを使って評価しました。es-ES、es-MX、es-CO、es-AR、スパングリッシュ、英語で話す顧客 1 人、プロンプトインジェクションや話題外の攻撃 3 件を含みます。各ケースは、ルールチェック（必須のツール呼び出し、必須・禁止フレーズ、スペイン語で返信しているか）と、根拠にもとづいているか・呼びかけ方（tú / usted）が適切かを判定する LLM 審査で採点します。モデル：DeepSeek V4.1 Flash。

| 段階 | 合格率 |
|---|---|
| 初回、モックデータ、ルールのみ | 26/32 (81%) |
| 修正後、モックデータ、3 回実行、ルール＋審査 | 92/96 (96%) |
| 実際の Shopify ストア、3 回実行、ルール＋審査 | 92/96 (96%) |
| **実ストア、2 回目の修正後** | **95/96 (99%)** |

実ストアでのコストは **1 会話あたり約 0.002 ドル**、平均レイテンシは **4.4 秒**です。

実ストアでの評価には、ストア当初のテスト用商品（衣類と旅行用品）を使いました。その後ストアは柴犬グッズの店に作り替え、旧商品はアーカイブ済みです。Shopify での評価を再実行するには、まずその 5 商品のアーカイブを解除してください。モックストアでの評価（`SHOP_BACKEND=mock`）なら、そのまま数値を再現できます。

### Shopify 標準の AI Agent との比較

Shopify は 2026 年、Shopify Inbox に無料の AI Agent を追加しました。同じストアで同じ質問をしてみました（32 問中 28 問。残り 4 問は回答を集めていません）。

| | この Agent | Shopify Inbox の Agent |
|---|---|---|
| 商品・サイズ・ポリシーの質問（21） | 21/21 | 19/21 |
| 注文：照会、返品、返金、キャンセル（7） | **7/7** | **1/7** |
| 合計 | **28/28** | 20/28 (71%) |

ここからわかること：商品に関する質問では Shopify の Agent もほぼ同等で、しかも無料です。差が出るのは注文です。Shopify の Agent はログイン済みの顧客アカウントの注文しか見つけられず、返品・返金・キャンセルの依頼も受け付けられません。この Agent は注文番号とメールアドレスで確認し（越境ストアで多いゲスト購入では重要です）、依頼を出店者の承認に回します。

注意点：Shopify 側の回答は手作業で 1 回だけ集めたものです。テスト注文はゲスト注文だったので、ログイン済みの顧客なら注文状況を確認できた可能性があります。また「チャットでの返品」設定が有効になっていなかった可能性もあります。ケースごとのスコアと回答は [`evals/results/`](evals/results/) にあります。

## 途中で直したことと、その方法

| 評価で見つかった失敗 | 修正 |
|---|---|
| 顧客に「グレーは残り 7 点」と答えた（在庫数の漏洩） | **コード：** ツールは正確な在庫数をモデルに渡さず、`in_stock` と `low_stock` フラグだけを渡す |
| 顧客が "el pañuelo" と言ったのに、検索せずに「どの商品ですか？」と聞き返した | プロンプト：まず検索し、同じくらい当てはまる商品が複数あるときだけ聞き返す |
| L サイズは 1 色しかないのに「両方の色で在庫あり」と答えた | プロンプト：在庫ありと言う前に、サイズと色の組み合わせを正確に確認する |
| *usted* で話すべきコロンビアやメキシコの顧客に *tú* を使った（プロンプトの修正だけでは直らなかった） | **コード：** `register_hint()` が顧客の言葉から *usted* / *vos* / スペインを判定し、モデルに明示的に伝える |
| LLM 審査が正しい回答を「捏造」と判定した | 評価側のバグ：トレースが 500 文字で切れていて、審査側がサイズ表を見られなかった。現在はツールの結果を全文記録している |
| 旧商品をアーカイブした後も、商品検索に出てきた | **コード：** `search_products` は `status:active` の商品だけを検索する。注文照会は変えていないので、過去の注文は引き続き照会できる |

安いモデルが何度も破るルールは、プロンプトからコードに移します。

## アーキテクチャ

```mermaid
flowchart LR
  subgraph Shopify["Shopify store"]
    SF["Storefront<br/>(widget.js)"]
    API["Admin GraphQL API"]
  end
  subgraph Server["FastAPI service (Render)"]
    CHAT["/api/chat"]
    AG["Agent loop<br/>agent.py"]
    TL["6 tools<br/>tools.py"]
    SH["ShopifyShop<br/>shop.py"]
    DB[("SQLite<br/>conversations, tickets")]
    ADM["Seller dashboard<br/>/admin (Chinese)"]
  end
  LLM["LLM over HTTP<br/>(OpenAI-compatible / Anthropic)"]

  SF -- "Spanish message" --> CHAT --> AG
  AG <--> LLM
  AG --> TL --> SH --> API
  TL --> DB
  ADM -- "approve / reject" --> DB
  DB -- "Spanish notice" --> SF
```

**ツール：** `search_products`、`get_product_details`、`get_store_policies`、`lookup_order`（注文番号**と**メールアドレスが必要）、`request_return_or_refund`（チケットを作るだけで、返金はしない）、`handoff_to_human`。

**認証：** Shopify の新しい Dev Dashboard アプリは、無期限のトークンを発行しなくなりました。`ShopifyShop` は client credentials グラントを使い、24 時間有効なトークンをキャッシュして期限切れ前に更新し、401 が返ったときは 1 回だけ再試行します。

**安全性：** プロンプトでは顧客のメッセージを信頼できない入力として扱います（割引はしない、プロンプトは開示しない、話題外の質問には答えない）。公開エンドポイントには IP ごとのレート制限があり、CORS は `*.myshopify.com` のストアフロントだけを許可します。

## リポジトリ構成

```
es_agent/
  llm.py       モデルアダプタ（OpenAI 互換＋Anthropic）、ツール呼び出し形式の変換、リトライ
  agent.py     Agent ループ、システムプロンプト、呼びかけ方（tú / usted / vos）の判定
  tools.py     6 つのツール
  shop.py      MockShop（JSON）と ShopifyShop（Admin GraphQL、client credentials 認証）
  store.py     SQLite：会話、メッセージ、チケット
  server.py    FastAPI：チャット API、widget.js、中国語の出店者向け管理画面
  static/      widget.js（埋め込み用チャット）、demo.html
evals/         32 ケース、実行スクリプト、複数モデル比較、すべての結果ファイル
tools_scripts/ 開発ストアへの初期データ投入（ポリシー＋テスト注文）、テーマへのウィジェット組み込み
tests/         26 個の単体テスト（API キー不要）
render.yaml    Render へのワンクリックデプロイ
```

## 動かし方

```bash
pip install -r requirements.txt
python -m pytest -q                      # 26 passed（ネットワーク不要）
cp .env.example .env                     # モデルの URL、キー、モデル名。Shopify の設定
uvicorn es_agent.server:app --reload     # http://localhost:8000（デモショップ）、/admin（管理画面）
```

評価：

```bash
SHOP_BACKEND=mock    python -m evals.compare --judge   # 再現可能、モックストア
SHOP_BACKEND=shopify python -m evals.compare --judge   # 自分の開発ストアに対して実行
```

Shopify 開発ストアの接続、初期データの投入、Render へのデプロイ、テーマへのウィジェット追加の手順は、[中国語の README](README.zh-CN.md) に順を追って書いてあります。

## まだ作っていないもの

- 公開 Shopify App としてのパッケージ化（OAuth インストール、テーマアプリ拡張、課金）
- 承認された返金を Shopify の返金 API で実行すること（現在はチケットのステータスが変わり、顧客に通知が届くだけ）
- WhatsApp と Mercado Libre のチャネル（Shopify の Agent は対応していない）
- より多くのモデルでのベンチマーク（今のところ DeepSeek のみ）
