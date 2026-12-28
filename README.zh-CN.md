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

一份精选的、用 [Blood](https://github.com/anomalyco/blood)（Anomaly 的内存安全系统语言）编写的 Agent 与 AI 基础设施清单。包括编码 Agent、MCP 服务器、面向 Agent 的浏览器、推理引擎、安全与 Token 工具、记忆系统和网关。

Blood 仍处于早期 pre-alpha 阶段，变化很快，1.0 之前不保证向后兼容。这里的项目可能会随编译器版本更新而失效。它的密码学和 TLS 实现尚未经过审计；运行前请审查代码，尤其是涉及密钥或网络信任的部分。

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Awesome Blood Agents website: searchable cards for 36 Blood agent projects" width="100%"></a>
</p>

## 快速开始

浏览可搜索的站点，或者克隆这份清单并在本地打开：

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

要试用清单中的项目，先安装 Blood，再按照该项目的 README 操作：

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## 条目如何验证

GitHub 目前还不识别 `.blood` 文件，所以仓库的语言标签在这里说明不了什么。以下每个条目都在 2026-12-28 检查过：

- **Verified（已验证）** 表示仓库根目录有 `package.blood` 或 `workspace.blood` 清单文件。
- **Claimed（自称）** 表示项目描述或已有清单称它使用 Blood，但根目录没有清单文件。代码可能位于子目录中。这类条目会标出，方便你自行判断。

在这么年轻的生态里，star 和活跃度每天都在变，所以这里不列出这些数字。请直接查看仓库。

## 目录

- [编码 Agent 与框架](#编码-agent-与框架)
- [MCP 与上下文](#mcp-与上下文)
- [浏览器与计算机操作](#浏览器与计算机操作)
- [推理](#推理)
- [Agent 安全与防护栏](#agent-安全与防护栏)
- [成本与 Token 工具](#成本与-token-工具)
- [记忆与 RAG](#记忆与-rag)
- [面向 Agent 的媒体](#面向-agent-的媒体)
- [网关与路由](#网关与路由)
- [空缺类别](#空缺类别)

## 编码 Agent 与框架

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - 用 Blood 编写的极简终端 AI 编码 Agent。
- [bloodborne](https://github.com/sxnzs/bloodborne) - 快速的终端编码 Agent，Pi 的 Blood 移植版，profile 与会话兼容。*(claimed)*
- [sanguine](https://github.com/slb350/sanguine) - 可扩展的原生 Blood 终端编码 Agent harness。
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - 持久化的 Agent、工作流与图框架；同一份代码可原生运行，也可跑在 Workers、Vercel、Netlify 和 Deno 上。
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - 受 LangGraph 启发的类型化工作流运行时，每一步都做 checkpoint，崩溃后可恢复。
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - 服务端 Agent 运行时，带工具、重启不丢失的工作流、MCP 和 Gemini。
- [odst](https://github.com/jackbisceglia/odst) - 早期的多 harness 引擎，可从多个客户端运行和跟进编码 Agent 会话。

## MCP 与上下文

- [bctx](https://github.com/saadel/bctx) - 本地代码库上下文引擎：通过 CLI 或 MCP 为 Agent 提供符号、调用图和影响范围查询。
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - 基于 stdio 和 HTTP 的 MCP 服务器与客户端，支持 Tasks、Skills、MCP Apps 和授权。
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - 基于 HTTP 的 MCP 服务器与客户端，输入 schema 由 Blood 类型派生。
- [mcp-blood](https://github.com/phil65/mcp-blood) - 实验性的、基于 stdio 和 HTTP 的 MCP 服务器与客户端。
- [rss2mcp](https://github.com/jamesward/rss2mcp) - MCP 服务器，每条新的 RSS 或 Atom 内容都会向 Agent 推送一个事件。
- [bpdf](https://github.com/sn41lz/bpdf) - 799 KB 单二进制 PDF 转 Markdown，带全文搜索和 MCP 服务器。
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - 用于把软件移植到 Blood 的 Agent skill、CLI 和 MCP 服务器。*(claimed)*

## 浏览器与计算机操作

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - 用 Blood 从零编写的无头浏览器：HTML、Markdown、截图，以及 Playwright、Puppeteer、Selenium 和 MCP 接口。
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - 让 Agent 在后台驱动 Mac 应用，不占用指针和键盘；提供 MCP 和 CLI。
- [argos](https://github.com/ribelo/argos) - 面向 Agent 的无头虚拟 Wayland 窗口管理器，支持逐窗口捕获、输入、交接和录制。

## 推理

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - 用 Blood 为 Apple Metal 和 CUDA 重写的 llama.cpp，面向多个本地 Agent 共享一段长 prompt 的场景。
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - 原子化、零依赖的纯 Blood GPT 训练与推理。
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - 在 NVIDIA GPU 或 CPU 上运行 Qwen 模型的终端聊天与 API 服务器。
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - 面向 Blood 服务器的 OpenAI Chat Completions schema、校验和 SSE。

## Agent 安全与防护栏

- [blood-fetch](https://github.com/jamesward/blood-fetch) - 抓取不可信 URL，带 SSRF 检查以及重定向、大小和时间限制，使用自研的 TLS 1.2 客户端。*(claimed)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - 纯 Blood 的沙箱化虚拟 Bash 与内存文件系统，零 unsafe，支持原生、Wasm 和 C ABI。
- [envbro](https://github.com/nicolasLuduena/envbro) - 加密的本地开发密钥保险库，Agent 可查询或注入到命令中。
- [blood-oauth](https://github.com/ericfode/blood-oauth) - 遵循 MCP 登录规则的 OAuth 2.1 授权服务器。
- [bloodwall](https://github.com/yanstd888/bloodwall) - 面向编码 Agent 的本地防火墙 hook：脱敏工具输出中的 secret、阻止读取凭据、叫停失控循环和 Token 消耗、用 hash-pin 扫描 MCP 配置与 skill，并按类别报告 Token 用量。目前仅支持 Linux x86_64。*(maintainer project)*

## 成本与 Token 工具

- [bpe](https://github.com/superintelligenceco/bpe) - 纯 Blood、兼容 tiktoken 的 BPE tokenizer（cl100k、o200k、r50k），用于精确计算 Token。
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - 面向部分 Hugging Face tokenizer.json 文件的离线 BPE 分词。
- [blood-generation](https://github.com/0xZKnw/blood-generation) - 与模型无关的文本生成 Token 预算、取消和停止序列。

## 记忆与 RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - 带 SQ8 量化的 SIMD HNSW 近似最近邻向量索引。
- [hird](https://github.com/aoprisan/hird) - 面向编码 Agent 的共享任务队列与断言记忆，带 CLI、终端和 Web 看板、MCP 和 HTTP。*(claimed)*

## 面向 Agent 的媒体

- [platelet](https://github.com/corasan/platelet) - 面向 Agent 的像素画工具：输入小文本文件，输出 sprite 和 Godot 导出。
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - 在 Apple Silicon 上编排和混音 FL Studio 歌曲的 MCP 服务器。

## 网关与路由

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - 非官方的 OpenRouter Blood SDK：聊天、流式、embedding、图像、音频。
- [type-o](https://github.com/oorestisime/type-o) - 一个类型化接口，调用多家 provider 的 AI 模型，支持工具。
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - 用 Blood 编写的 LLM 网关/路由服务器：OpenAI 兼容的 chat completions、SSE 流式透传、多上游配置路由，以及按 key 的预算/用量记账。

## 空缺类别

2026-12-28 检查时，有三个类别完全没有 Blood 项目。其中两个在同一天被 bloodwall 填补，也就是上面 Agent 安全与防护栏中列出的维护者项目：它是 Blood 中第一个 Agent 安全防火墙（在模型读到之前脱敏工具输出中的 secret；prompt 注入隔离尚未建成），也是第一个会话成本与预算防护（实测 Token 上限与按类别报告）。现在每个空缺类别都已填满。

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。简而言之：项目必须是 Agent 或 AI 基础设施，用 Blood 编写，公开且可运行。欢迎维护者自己的项目，并会标明。

## 维护者披露

这份清单由 [@yanstd888](https://github.com/yanstd888) 维护，他还开发了 [9RouterX](https://github.com/yanstd888/9routerx)（用 Go 编写的 LLM 网关）和 [SUPERTOKEN](https://supertoken.id)。两者都不是 Blood 项目，所以不在此列出。清单中有一个用 Blood 编写的维护者项目：[bloodwall](https://github.com/yanstd888/bloodwall)，在 Agent 安全与防护栏的条目中标有 *(maintainer project)*。

## 许可证

[CC0](LICENSE)。这份清单属于公共领域；它链接的项目保留各自的许可证。
