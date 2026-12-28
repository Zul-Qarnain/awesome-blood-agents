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

Daftar terkurasi infrastruktur agen dan AI yang ditulis dengan [Blood](https://github.com/anomalyco/blood), bahasa sistem memory-safe dari Anomaly. Agen coding, server MCP, browser untuk agen, mesin inferensi, tooling keamanan dan token, memori, gateway.

Blood masih early pre-alpha. Bahasanya berubah cepat, tanpa kompatibilitas mundur sebelum 1.0. Proyek di sini bisa rusak di antara rilis compiler. Kriptografi dan TLS-nya belum diaudit; periksa kodenya sebelum menjalankan, terutama yang menyentuh kunci atau kepercayaan jaringan.

<p align="center">
  <a href="https://yanstd.dev/awesome-blood-agents/"><img src="assets/site.png" alt="Situs Awesome Blood Agents: kartu yang bisa dicari untuk 36 proyek agen Blood" width="100%"></a>
</p>

## Mulai cepat

Jelajahi situs yang bisa dicari, atau clone daftarnya dan buka secara lokal:

```sh
git clone https://github.com/yanstd888/awesome-blood-agents.git
cd awesome-blood-agents
open docs/index.html   # macOS; use xdg-open on Linux, start on Windows
```

Untuk mencoba proyek dari daftar ini, install Blood dulu, lalu ikuti README proyek tersebut:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Cara entri diverifikasi

GitHub belum mengenali file `.blood`, jadi label bahasa di repository tidak membuktikan apa pun di sini. Setiap entri di bawah diperiksa pada 2026-12-28:

- **Terverifikasi** berarti manifest `package.blood` atau `workspace.blood` ada di root repository.
- **Diklaim** berarti deskripsi atau daftar yang sudah ada menyebut Blood, tetapi tidak ada manifest di root yang ditemukan. Kodenya mungkin berada di subdirektori. Entri seperti ini ditandai agar kamu bisa menilai sendiri.

Star dan aktivitas berubah setiap hari di ekosistem semuda ini, jadi tidak dicetak di sini. Periksa repository-nya.

## Daftar isi

- [Agen coding dan framework](#agen-coding-dan-framework)
- [MCP dan konteks](#mcp-dan-konteks)
- [Browser dan penggunaan komputer](#browser-dan-penggunaan-komputer)
- [Inferensi](#inferensi)
- [Keamanan agen dan guardrail](#keamanan-agen-dan-guardrail)
- [Tooling biaya dan token](#tooling-biaya-dan-token)
- [Memori dan RAG](#memori-dan-rag)
- [Media untuk agen](#media-untuk-agen)
- [Gateway dan routing](#gateway-dan-routing)
- [Baris kosong](#baris-kosong)

## Agen coding dan framework

- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - Agen coding AI terminal minimal yang ditulis dengan Blood.
- [bloodborne](https://github.com/sxnzs/bloodborne) - Agen coding terminal cepat, port Pi ke Blood dengan profil dan sesi yang kompatibel. *(diklaim)*
- [sanguine](https://github.com/slb350/sanguine) - Harness agen coding native-Blood yang bisa diperluas untuk terminal.
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - Framework agen, workflow, dan graph yang tahan lama; kode yang sama berjalan native dan di Workers, Vercel, Netlify, dan Deno.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - Runtime workflow typed terinspirasi LangGraph yang membuat checkpoint di setiap langkah agar selamat dari crash.
- [agent-fx-blood](https://github.com/jimmystridh/agent-fx-blood) - Runtime agen sisi server dengan tools, workflow tahan restart, MCP, dan Gemini.
- [odst](https://github.com/jackbisceglia/odst) - Mesin multi-harness awal untuk menjalankan dan mengikuti sesi agen coding dari beberapa client.

## MCP dan konteks

- [bctx](https://github.com/saadel/bctx) - Mesin konteks codebase lokal: pencarian simbol, call-graph, dan dampak untuk agen lewat CLI atau MCP.
- [blood-mcp (jamesward)](https://github.com/jamesward/blood-mcp) - Server dan client MCP lewat stdio dan HTTP, dengan Tasks, Skills, MCP Apps, dan otorisasi.
- [blood-mcp (ericfode)](https://github.com/ericfode/blood-mcp) - Server dan client MCP lewat HTTP, dengan skema input yang diturunkan dari tipe Blood.
- [mcp-blood](https://github.com/phil65/mcp-blood) - Server dan client MCP eksperimental lewat stdio dan HTTP.
- [rss2mcp](https://github.com/jamesward/rss2mcp) - Server MCP yang mengirim event ke agen untuk setiap item RSS atau Atom baru.
- [bpdf](https://github.com/sn41lz/bpdf) - PDF-ke-Markdown satu binary 799 KB dengan pencarian full-text dan server MCP.
- [blood-anything](https://github.com/cmdr-chara/blood-anything) - Skill agen, CLI, dan server MCP untuk mem-porting software ke Blood. *(diklaim)*

## Browser dan penggunaan komputer

- [blood-browser](https://github.com/context-dot-dev/blood-browser) - Browser headless yang ditulis dari nol dengan Blood: HTML, Markdown, screenshot, dan antarmuka Playwright, Puppeteer, Selenium, serta MCP.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - Membuat agen bisa mengendalikan aplikasi Mac di latar belakang tanpa mengambil alih pointer atau keyboard; MCP dan CLI.
- [argos](https://github.com/ribelo/argos) - Window manager Wayland virtual headless untuk agen, dengan capture per-window, input, handoff, dan perekaman.

## Inferensi

- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - llama.cpp yang dibangun ulang dengan Blood untuk Apple Metal dan CUDA, ditujukan untuk banyak agen lokal yang berbagi satu prompt panjang.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Training dan inferensi GPT atomik tanpa dependensi dengan Blood murni.
- [bloody-tokens](https://github.com/mixlayer/bloody-tokens) - Chat terminal dan server API yang menjalankan model Qwen di GPU NVIDIA atau CPU.
- [blood-llm-api](https://github.com/0xZKnw/blood-llm-api) - Skema OpenAI Chat Completions, validasi, dan SSE untuk server Blood.

## Keamanan agen dan guardrail

- [blood-fetch](https://github.com/jamesward/blood-fetch) - Mengambil URL tak tepercaya dengan pemeriksaan SSRF dan batas redirect, ukuran, serta waktu, memakai client TLS 1.2 buatannya sendiri. *(diklaim)*
- [bloodkit](https://github.com/ilyasakin/bloodkit) - Bash virtual tersandbox dan filesystem in-memory dengan Blood murni, nol unsafe, native, Wasm, dan C ABI.
- [envbro](https://github.com/nicolasLuduena/envbro) - Vault lokal terenkripsi untuk kunci dev yang bisa dicari agen atau disuntikkan ke perintah.
- [blood-oauth](https://github.com/ericfode/blood-oauth) - Server otorisasi OAuth 2.1 yang mengikuti aturan sign-in MCP.
- [bloodwall](https://github.com/yanstd888/bloodwall) - Hook firewall lokal untuk agen coding: meredaksi secret dari output tool, memblokir pembacaan kredensial, menghentikan loop tak terkendali dan pengeluaran token, memindai konfigurasi MCP dan skill dengan hash-pin, serta melaporkan pemakaian token per kelas. Untuk sekarang hanya Linux x86_64. *(proyek maintainer)*

## Tooling biaya dan token

- [bpe](https://github.com/superintelligenceco/bpe) - Tokenizer BPE kompatibel tiktoken dengan Blood murni (cl100k, o200k, r50k) untuk penghitungan token yang persis.
- [blood-tokenizers](https://github.com/0xZKnw/blood-tokenizers) - Tokenisasi BPE offline untuk sebagian file tokenizer.json Hugging Face.
- [blood-generation](https://github.com/0xZKnw/blood-generation) - Anggaran token, pembatalan, dan stop sequence untuk generasi teks, agnostik terhadap model.

## Memori dan RAG

- [hnsw](https://github.com/superintelligenceco/hnsw) - Indeks vektor approximate nearest-neighbor HNSW SIMD dengan kuantisasi SQ8.
- [hird](https://github.com/aoprisan/hird) - Antrean tugas bersama dan memori assertion untuk agen coding, dengan CLI, board terminal dan web, MCP, dan HTTP. *(diklaim)*

## Media untuk agen

- [platelet](https://github.com/corasan/platelet) - Tool pixel-art untuk agen: file teks kecil masuk, sprite dan ekspor Godot keluar.
- [blood-fl-mcp](https://github.com/ayayaQ/blood-fl-mcp) - Server MCP untuk menyusun dan mencampur lagu di FL Studio pada Apple Silicon.

## Gateway dan routing

- [openrouter-blood-sdk](https://github.com/oieduardorabelo/openrouter-blood-sdk) - SDK OpenRouter tidak resmi untuk Blood: chat, streaming, embedding, gambar, audio.
- [type-o](https://github.com/oorestisime/type-o) - Satu antarmuka typed untuk memanggil model AI dari beberapa provider, dengan tools.
- [bloodrouter](https://github.com/Wiliyantoro/bloodrouter) - Server gateway/router LLM dengan Blood: chat completions kompatibel OpenAI dengan passthrough streaming SSE, routing konfigurasi multi-upstream, dan akuntansi anggaran/pemakaian per kunci.

## Baris kosong

Diperiksa pada 2026-12-28, tiga kategori tidak punya proyek Blood sama sekali. Dua di antaranya terisi pada hari yang sama oleh bloodwall, proyek maintainer yang terdaftar di Keamanan agen dan guardrail di atas: itu firewall keamanan agen pertama dengan Blood (redaksi secret pada output tool sebelum model membacanya; karantina prompt-injection belum dibangun) dan penjaga biaya serta anggaran sesi pertama (batas token terukur dan pelaporan per kelas). Setiap baris kosong sekarang sudah terisi.

## Berkontribusi

Lihat [CONTRIBUTING.md](CONTRIBUTING.md). Versi singkatnya: proyek harus berupa infrastruktur agen atau AI, ditulis dengan Blood, publik, dan bisa dijalankan. Proyek maintainer diterima dan ditandai sebagai proyek maintainer.

## Pengungkapan maintainer

Daftar ini dikelola oleh [@yanstd888](https://github.com/yanstd888), yang juga membangun [9RouterX](https://github.com/yanstd888/9routerx), gateway LLM yang ditulis dengan Go, dan [SUPERTOKEN](https://supertoken.id). Keduanya bukan proyek Blood, jadi tidak terdaftar di sini. Satu proyek maintainer yang ditulis dengan Blood terdaftar: [bloodwall](https://github.com/yanstd888/bloodwall), ditandai *(proyek maintainer)* pada entrinya di Keamanan agen dan guardrail.

## Lisensi

[CC0](LICENSE). Daftar ini domain publik; proyek yang ditautkannya tetap memakai lisensi masing-masing.
