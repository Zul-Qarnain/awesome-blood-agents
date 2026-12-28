<p align="center">
  <img src="assets/banner.png" alt="Awesome Blood Agents" width="100%">
</p>

<p align="center">
  <a href="https://yanstd888.github.io/awesome-blood-agents/"><img alt="Website" src="https://img.shields.io/badge/website-awesome--blood--agents-ff1739?style=flat-square"></a>
  <a href="https://github.com/anomalyco/blood"><img alt="Blood" src="https://img.shields.io/badge/language-Blood-ed2344?style=flat-square"></a>
  <img alt="Projects" src="https://img.shields.io/badge/projects-36-860322?style=flat-square">
  <img alt="Verified" src="https://img.shields.io/badge/verified-32-860322?style=flat-square">
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-ff7c83?style=flat-square"></a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README.hi.md">हिन्दी</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.pt-BR.md">Português</a> | <a href="README.ja.md">日本語</a> | <a href="README.id.md">Bahasa Indonesia</a>
</p>

# Awesome Blood Agents

Anomaly のメモリセーフなシステム言語 [Blood](https://github.com/anomalyco/blood) で書かれた、エージェントおよび AI インフラストラクチャの厳選リストです。コーディングエージェント、MCP サーバー、エージェント向けブラウザ、推論エンジン、セキュリティとトークンのツール、メモリ、ゲートウェイを収録しています。

Blood は初期のプレアルファです。変化が速く、1.0 までは後方互換性がありません。ここに載っているプロジェクトがコンパイラのリリースごとに壊れることも想定してください。暗号と TLS は未監査です。実行前にコードを確認してください。特に鍵やネットワークの信頼に関わるものは注意が必要です。

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Awesome Blood Agents website: searchable cards for 36 Blood agent projects" width="100%"></a>
</p>

## クイックスタート

検索できるサイトを見るか、リストをクローンしてローカルで開いてください。

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

リストのプロジェクトを試すには、まず Blood をインストールし、そのプロジェクトの README に従ってください。

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## エントリの検証方法

GitHub はまだ `.blood` ファイルを認識しないため、リポジトリの言語ラベルはここでは何の証明にもなりません。以下の各エントリは 2026-12-28 に確認しました。

- **Verified（検証済み）** は、リポジトリのルートに `package.blood` または `workspace.blood` マニフェストがあることを意味します。
- **Claimed（申告）** は、説明や既存のリストでは Blood とされていますが、ルートにマニフェストが見つからなかったことを意味します。コードはサブディレクトリにあるかもしれません。自分で判断できるよう、これらのエントリには印を付けています。

これほど若いエコシステムではスター数や活動が毎日変わるため、ここには載せていません。リポジトリを確認してください。

## 目次

- [コーディングエージェントとフレームワーク](#コーディングエージェントとフレームワーク)
- [MCP とコンテキスト](#mcp-とコンテキスト)
- [ブラウザとコンピュータ操作](#ブラウザとコンピュータ操作)
- [推論](#推論)
- [エージェントのセキュリティとガードレール](#エージェントのセキュリティとガードレール)
- [コストとトークンのツール](#コストとトークンのツール)
- [メモリと RAG](#メモリと-rag)
- [エージェント向けメディア](#エージェント向けメディア)
- [ゲートウェイとルーティング](#ゲートウェイとルーティング)
- [空の行](#空の行)

## コーディングエージェントとフレームワーク

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Blood で書かれた、最小限のターミナル AI コーディングエージェント。
- [bloodborne](https://github.com/sxnzs/bloodborne) - 高速なターミナルコーディングエージェント。互換性のあるプロファイルとセッションを備えた Pi の Blood 移植版。*(claimed)*
- [sanguine](https://github.com/slb350/sanguine) - ターミナル向けの拡張可能なネイティブ Blood コーディングエージェントハーネス。
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - 永続的なエージェント、ワークフロー、グラフのフレームワーク。同じコードがネイティブと Workers、Vercel、Netlify、Deno で動作します。
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - LangGraph に着想を得た型付きワークフロー実行環境。クラッシュから復旧できるよう、すべてのステップをチェックポイントします。
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - ツール、再起動に耐えるワークフロー、MCP、Gemini を備えたサーバー側エージェント実行環境。
- [odst](https://github.com/jackbisceglia/odst) - 複数のクライアントからコーディングエージェントのセッションを実行し、追跡できる初期のマルチハーネスエンジン。

## MCP とコンテキスト

- [bctx](https://github.com/saadel/bctx) - エージェント向けのローカルコードベースコンテキストエンジン。CLI または MCP 経由でシンボル、コールグラフ、影響範囲を検索できます。
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - stdio と HTTP 上の MCP サーバーとクライアント。Tasks、Skills、MCP Apps、認可に対応しています。
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - HTTP 上の MCP サーバーとクライアント。入力スキーマは Blood の型から導出されます。
- [mcp-blood](https://github.com/phil65/mcp-blood) - stdio と HTTP 上の実験的な MCP サーバーとクライアント。
- [rss2mcp](https://github.com/jamesward/rss2mcp) - 新しい RSS または Atom アイテムごとにエージェントへイベントを送る MCP サーバー。
- [bpdf](https://github.com/sn41lz/bpdf) - 全文検索と MCP サーバーを備えた、799 KB の単一バイナリ PDF-to-Markdown。
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - ソフトウェアを Blood へ移植するためのエージェントスキル、CLI、MCP サーバー。*(claimed)*

## ブラウザとコンピュータ操作

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Blood でゼロから書かれたヘッドレスブラウザ。HTML、Markdown、スクリーンショット、Playwright、Puppeteer、Selenium、MCP のインターフェースを備えています。
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - ポインタやキーボードを奪うことなく、エージェントがバックグラウンドで Mac アプリを操作できます。MCP と CLI に対応しています。
- [argos](https://github.com/ribelo/argos) - エージェント向けのヘッドレス仮想 Wayland ウィンドウマネージャ。ウィンドウごとのキャプチャ、入力、引き継ぎ、記録に対応しています。

## 推論

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - Apple Metal と CUDA 向けに Blood で再構築された llama.cpp。1 つの長いプロンプトを共有する多くのローカルエージェントを想定しています。
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - 純粋な Blood による、アトミックで依存関係のない GPT の学習と推論。
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - NVIDIA GPU または CPU で Qwen モデルを実行するターミナルチャットと API サーバー。
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - Blood サーバー向けの OpenAI Chat Completions スキーマ、検証、SSE。

## エージェントのセキュリティとガードレール

- [blood-fetch](https://github.com/jamesward/blood-fetch) - SSRF チェックとリダイレクト、サイズ、時間の制限を備え、独自の TLS 1.2 クライアントを使って信頼できない URL を取得します。*(claimed)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - 純粋な Blood によるサンドボックス化された仮想 Bash とインメモリファイルシステム。unsafe ゼロで、ネイティブ、Wasm、C ABI に対応しています。
- [envbro](https://github.com/nicolasLuduena/envbro) - エージェントが検索したりコマンドに注入したりできる、開発用鍵の暗号化ローカルボールト。
- [blood-oauth](https://github.com/ericfode/blood-oauth) - MCP のサインインルールに従う OAuth 2.1 認可サーバー。
- [bloodwall](https://github.com/yanstd888/bloodwall) - コーディングエージェント向けのローカルファイアウォールフック。ツール出力からシークレットを墨消しし、認証情報の読み取りをブロックし、暴走するループとトークン消費を止め、ハッシュピンで MCP 設定とスキルをスキャンし、クラスごとにトークン使用量を報告します。当面は Linux x86_64 のみです。*(maintainer project)*

## コストとトークンのツール

- [bpe](https://github.com/superintelligenceco/bpe) - 正確なトークン計数のための、純粋な Blood による tiktoken 互換 BPE トークナイザ（cl100k、o200k、r50k）。
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - Hugging Face tokenizer.json ファイルのサブセット向けオフライン BPE トークン化。
- [blood-generation](https://github.com/0xZKnw/blood-generation) - モデルに依存しない、テキスト生成向けのトークン予算、キャンセル、停止シーケンス。

## メモリと RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - SQ8 量子化を備えた SIMD HNSW 近似最近傍ベクトルインデックス。
- [hird](https://github.com/aoprisan/hird) - コーディングエージェント向けの共有タスクキューとアサーションのメモリ。CLI、ターミナルと Web のボード、MCP、HTTP に対応しています。*(claimed)*

## エージェント向けメディア

- [platelet](https://github.com/corasan/platelet) - エージェント向けピクセルアートツール。小さなテキストファイルを入れると、スプライトと Godot エクスポートが出てきます。
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - Apple Silicon 上の FL Studio で曲をアレンジし、ミックスする MCP サーバー。

## ゲートウェイとルーティング

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - Blood 向け非公式 OpenRouter SDK。チャット、ストリーミング、埋め込み、画像、音声に対応しています。
- [type-o](https://github.com/oorestisime/type-o) - ツールを備え、複数のプロバイダから AI モデルを呼び出すための 1 つの型付きインターフェース。
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - Blood の LLM ゲートウェイ／ルーターサーバー。OpenAI 互換のチャット補完と SSE ストリーミングのパススルー、複数アップストリームの設定ルーティング、キーごとの予算と使用量の計上に対応しています。

## 空の行

2026-12-28 に確認した時点で、3 つのカテゴリには Blood プロジェクトがまったくありませんでした。そのうち 2 つは同日に bloodwall によって埋められました。bloodwall は上記のエージェントのセキュリティとガードレールに載っているメンテナのプロジェクトで、Blood 初のエージェントセキュリティファイアウォール（モデルが読む前のツール出力におけるシークレットの墨消し。プロンプトインジェクションの隔離はまだ構築されていません）であり、初のセッションコストと予算のガード（計測トークンの上限とクラスごとの報告）でもあります。空の行はすべて埋まりました。

## コントリビューション

[CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。要約すると、プロジェクトはエージェントまたは AI インフラストラクチャであり、Blood で書かれ、公開され、実行可能でなければなりません。メンテナのプロジェクトも歓迎し、その旨を明記します。

## メンテナの開示

このリストは [@yanstd888](https://github.com/yanstd888) が維持しています。彼は Go で書かれた LLM ゲートウェイ [9RouterX](https://github.com/yanstd888/9routerx) と [SUPERTOKEN](https://supertoken.id) も構築しています。どちらも Blood プロジェクトではないため、ここには載せていません。Blood で書かれたメンテナのプロジェクトは 1 つ載っています。[bloodwall](https://github.com/yanstd888/bloodwall) で、エージェントのセキュリティとガードレールのエントリに *(maintainer project)* と明記されています。

## ライセンス

[CC0](LICENSE)。リストはパブリックドメインです。リンク先のプロジェクトはそれぞれのライセンスを保持します。
