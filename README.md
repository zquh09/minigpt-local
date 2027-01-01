Repository name:
minigpt-local

Description:
🧠 MiniGPT [v0.1]: 56M autoregressive Transformer pretrained from scratch (PyTorch, RoPE, RMSNorm, SwiGLU, Tied-BPE16K, MinHash-LSH, EMA). 🖥 Tauri 2 + Rust studio: CSP, WebWorker plugins, BM25-RAG, OCR. 🤖 Hybrid SLM+Qwen/Ollama agent with tainted [READ/WRITE/RUN] sandbox & 114+ tests ✨

Choose visibility:
Public

Add README:
Off

Add .gitignore:
No .gitignore

Add license:
No license

Choose hash algorithm:
SHA-1

---

Topics:
llm, pytorch, rust, tauri, local-ai, from-scratch, transformer, rope, swiglu, rag, bm25, ollama, qwen, ai-agent, machine-learning, deep-learning, desktop-app, educational-project, open-source

---

Expanded description (for Release / About / README):

🧠 MiniGPT: Local-First SLM & Agentic Workspace (v0.1)

MiniGPT is an open-source research and engineering platform for the full lifecycle of small language models (SLM/LLM) run locally: from BPE tokenization and from-scratch pretraining to TorchScript/tch-rs inference, hybrid agent orchestration, and a Codex-inspired desktop workspace.

📑 Scientific & Engineering Architecture

· Model Architecture: Decoder-only Autoregressive Transformer (56M parameters).
· Normalization & Positional Encoding: Pre-RMSNorm, Rotary Position Embeddings (RoPE) with dynamic context-length extrapolation (512 / 1024 tokens).
· Layers & Activations: SwiGLU FFN, Multi-Head Causal Self-Attention with KV-cache, Tied Input/Output Embeddings (~32% parameter budget savings).
· Tokenization: Byte-Pair Encoding (BPE), vocab 16K / 36K (HuggingFace tokenizer.json), reserved special tokens [BOS], [EOS], [PAD], [UNK] before BPE training.
· Training & Stability: AdamW with decoupled Weight Decay (0.1 for matrices, 0 for bias/norm), bf16 mixed precision, Gradient Checkpointing, Gradient Accumulation, Exponential Moving Average (EMA) of weights, Cosine / WSD scheduling.
· Data & Preprocessing: Mixed-domain corpus (40% Code / 40% Text / 20% Instruction), streaming MinHash-LSH deduplication (128 permutations, 5-grams, Jaccard ≥ 0.85) + SHA-256 exact match, heuristic Quality Filter, domain-aware Sequence Packing into memory-mapped uint16 streams.
· Post-training: Supervised Fine-Tuning (SFT) with response-only loss masking and a unified chat template shared between Python and Rust.
· Inference & Bridge: TorchScript / tch-rs (LibTorch) native path plus fallback Python IPC bridge (stdio JSONL).

🖥 Desktop Workspace (Tauri 2 + Rust)

· Frontend: Vanilla HTML/CSS/JS (no heavy SPA frameworks), adaptive design system, Light/Dark/System themes, custom accent colors.
· Chat & Context: Branched history, draft autosave, Markdown with syntax highlighting, token/speed statistics (tok/s).
· Agent Subsystem: [READ] / [WRITE] / [RUN] protocol with dry-run, taint-tracking (RAG/Web/OCR/GitHub), one-time confirmations, diff previews, timeouts, and ENV secret scrubbing.
· Hybrid Orchestrator: Local SLM (56M) for conversation + Qwen2.5-Coder (1.5B/3B/7B) via Ollama for tool-calling and complex coding tasks.
· Retrieval & Tools: BM25 indexing over workspace/, web search (DuckDuckGo HTML + Wikipedia API) with SSRF validation of redirects and IPs, OCR via Tesseract (rus+eng).
· Plugin System: Isolated Web Worker RPC, plugin.json manifest, granular permissions (chat.read, fs.read/write, rag.query, network, clipboard.write), SHA-256 integrity verification on every load.
· Security: Strict Content Security Policy, Markdown sanitization, token storage via Windows Credential Manager (keyring), path-traversal and prompt-injection defenses.

🧪 Verification

· 114+ unit / integration / golden tests (pytest).
· Static analysis: JS (node --check), Python (compileall), Rust (cargo check).
· UI contract tests (197 selectors, 30 Tauri commands).
· Synthetic and real pipeline smoke runs (train → SFT → export → parity).

⚠️ Limitations

Educational research release. A 56M-parameter model belongs to the GPT-2 class: it demonstrates coherent local generation and templated code but does not replace frontier LLMs (Claude / GPT / Astra). The 56M agent loop is unstable without external Qwen; workspace/ is not an OS sandbox; reasoning modes are implemented as orchestration wrappers.
