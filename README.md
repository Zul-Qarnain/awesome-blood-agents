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

<p align="center"><b>English</b> | <a href="README.hi.md">हिन्दी</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.pt-BR.md">Português</a> | <a href="README.ja.md">日本語</a> | <a href="README.id.md">Bahasa Indonesia</a></p>

# Awesome Blood Agents

A curated list of agent and AI infrastructure written in [Blood](https://github.com/anomalyco/blood), Anomaly's memory-safe systems language. Coding agents, MCP servers, browsers for agents, inference engines, security and token tooling, memory, gateways.

Blood is early pre-alpha. It changes fast, with no backward compatibility before 1.0. Expect projects here to break between compiler releases. Its cryptography and TLS are unaudited; review code before you run it, especially anything that touches keys or network trust.

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Awesome Blood Agents website: searchable cards for 36 Blood agent projects" width="100%"></a>
</p>

## Quick start

Browse the searchable site, or clone the list and open it locally:

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

To try a project from the list, install Blood first, then follow that project's README:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## How entries are verified

GitHub does not recognize `.blood` files yet, so the language label on a repository proves nothing here. Every entry below was checked on 2026-12-28:

- **Verified** means a `package.blood` or `workspace.blood` manifest sits at the repository root.
- **Claimed** means the description or an existing list says Blood, but no root manifest was found. The code may live in a subdirectory. These entries are marked so you can judge for yourself.

Stars and activity change daily in an ecosystem this young, so they are not printed here. Check the repository.

## Contents

- [Coding agents and frameworks](#coding-agents-and-frameworks)
- [MCP and context](#mcp-and-context)
- [Browser and computer use](#browser-and-computer-use)
- [Inference](#inference)
- [Agent security and guardrails](#agent-security-and-guardrails)
- [Cost and token tooling](#cost-and-token-tooling)
- [Memory and RAG](#memory-and-rag)
- [Media for agents](#media-for-agents)
- [Gateways and routing](#gateways-and-routing)
- [Empty rows](#empty-rows)

## Coding agents and frameworks

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Minimal terminal AI coding agent written in Blood.
- [bloodborne](https://github.com/sxnzs/bloodborne) - Fast terminal coding agent, a Blood port of Pi with compatible profiles and sessions. *(claimed)*
- [sanguine](https://github.com/slb350/sanguine) - Extensible native-Blood coding agent harness for the terminal.
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - Durable agent, workflow, and graph framework; the same code runs native and on Workers, Vercel, Netlify, and Deno.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - LangGraph-inspired typed workflow runtime that checkpoints every step to survive crashes.
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - Server-side agent runtime with tools, restart-proof workflows, MCP, and Gemini.
- [odst](https://github.com/jackbisceglia/odst) - Early multi-harness engine to run and follow coding-agent sessions from several clients.

## MCP and context

- [bctx](https://github.com/saadel/bctx) - Local codebase context engine: symbol, call-graph, and impact lookup for agents via CLI or MCP.
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - MCP servers and clients over stdio and HTTP, with Tasks, Skills, MCP Apps, and authorization.
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - MCP servers and clients over HTTP, with input schemas derived from Blood types.
- [mcp-blood](https://github.com/phil65/mcp-blood) - Experimental MCP servers and clients over stdio and HTTP.
- [rss2mcp](https://github.com/jamesward/rss2mcp) - MCP server that pushes an event to agents for each new RSS or Atom item.
- [bpdf](https://github.com/sn41lz/bpdf) - 799 KB single-binary PDF-to-Markdown with full-text search and an MCP server.
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - Agent skill, CLI, and MCP server for porting software to Blood. *(claimed)*

## Browser and computer use

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Headless browser written from scratch in Blood: HTML, Markdown, screenshots, and Playwright, Puppeteer, Selenium, and MCP interfaces.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Lets agents drive Mac apps in the background without taking the pointer or keyboard; MCP and CLI.
- [argos](https://github.com/ribelo/argos) - Headless virtual Wayland window manager for agents, with per-window capture, input, handoff, and recording.

## Inference

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - llama.cpp rebuilt in Blood for Apple Metal and CUDA, aimed at many local agents sharing one long prompt.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Atomic, dependency-free GPT training and inference in pure Blood.
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - Terminal chat and API server running Qwen models on NVIDIA GPU or CPU.
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - OpenAI Chat Completions schemas, validation, and SSE for Blood servers.

## Agent security and guardrails

- [blood-fetch](https://github.com/jamesward/blood-fetch) - Fetches untrusted URLs with SSRF checks and redirect, size, and time limits, using its own TLS 1.2 client. *(claimed)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - Sandboxed virtual Bash and in-memory filesystem in pure Blood, zero unsafe, native, Wasm, and C ABI.
- [envbro](https://github.com/nicolasLuduena/envbro) - Encrypted local vault for dev keys that agents can look up or inject into commands.
- [blood-oauth](https://github.com/ericfode/blood-oauth) - OAuth 2.1 authorization server following MCP sign-in rules.
- [bloodwall](https://github.com/yanstd888/bloodwall) - Local firewall hook for coding agents: redacts secrets from tool output, blocks credential reads, stops runaway loops and token spend, scans MCP configs and skills with hash-pins, and reports token use by class. Linux x86_64 only for now. *(maintainer project)*

## Cost and token tooling

- [bpe](https://github.com/superintelligenceco/bpe) - Pure-Blood tiktoken-compatible BPE tokenizer (cl100k, o200k, r50k) for exact token counting.
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - Offline BPE tokenization for a subset of Hugging Face tokenizer.json files.
- [blood-generation](https://github.com/0xZKnw/blood-generation) - Token budgets, cancellation, and stop sequences for text generation, model-agnostic.

## Memory and RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - SIMD HNSW approximate nearest-neighbor vector index with SQ8 quantization.
- [hird](https://github.com/aoprisan/hird) - Shared task queue and assertion memory for coding agents, with CLI, terminal and web boards, MCP, and HTTP. *(claimed)*

## Media for agents

- [platelet](https://github.com/corasan/platelet) - Pixel-art tool for agents: small text file in, sprites and Godot export out.
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - MCP server to arrange and mix songs in FL Studio on Apple Silicon.

## Gateways and routing

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - Unofficial OpenRouter SDK for Blood: chat, streaming, embeddings, images, audio.
- [type-o](https://github.com/oorestisime/type-o) - One typed interface to call AI models from several providers, with tools.
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - LLM gateway/router server in Blood: OpenAI-compatible chat completions with SSE streaming passthrough, multi-upstream config routing, and per-key budget/usage accounting.

## Empty rows

Checked on 2026-12-28, three categories had no Blood project at all. Two of them were filled the same day by bloodwall, the maintainer project listed under Agent security and guardrails above: it is the first agent security firewall in Blood (secret redaction on tool output before a model reads it; prompt-injection quarantine is not built yet) and the first session cost and budget guard (measured-token caps and per-class reporting). Every empty row is now filled.

## Listed here?

If your project is on this list, you can add this badge to your README:

```md
[![Listed on Awesome Blood Agents](https://img.shields.io/badge/listed%20on-awesome--blood--agents-ff1739?style=flat-square)](https://github.com/yanstd888/awesome-blood-agents)
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: the project must be agent or AI infrastructure, written in Blood, public, runnable. Maintainer projects are welcome and marked as such.

## Maintainer disclosure

This list is maintained by [@yanstd888](https://github.com/yanstd888), who also builds [9RouterX](https://github.com/yanstd888/9routerx), an LLM gateway written in Go, and [SUPERTOKEN](https://supertoken.id). Neither is a Blood project, so neither is listed here. One maintainer project written in Blood is listed: [bloodwall](https://github.com/yanstd888/bloodwall), marked *(maintainer project)* in its entry under Agent security and guardrails.

## License

[CC0](LICENSE). The list is public domain; the projects it links to keep their own licenses.
