### ExotericTar

Systems, vertical SaaS, and deterministic tooling — London, UK.  
Portfolio & engineering notes: **https://shattradingle.github.io/**

| System | Stack & Core Mechanism | Measured Proof |
| :--- | :--- | :--- |
| **[DockCheck](https://github.com/shattradingle/dockcheck)** ([live](https://dockcheck.tier3claims.com)) | Deterministic parcel/LTL & 3PL auditor; Python FastAPI + zero-dep CF Worker JS, immutable cents SQLite ledger, `Idempotency-Key` | `98,368 rows/s` JS · `41,630 rows/s` Python · cent-exact parity |
| **[wa-agent-bridge](https://github.com/shattradingle/wa-agent-bridge)** | Polyglot Go (`whatsmeow`) + Python stdlib async bridge, LID self-chat filter, anti-echo state machine | Shared cross-language JSON contract tests (`16` Go + `90` pytest) |
| **[llm-router](https://github.com/shattradingle/llm-router)** | Stdlib OpenAI-compatible role router, serial pilot gate, spend caps, fsynced JSONL resume | `14,261 items/s` · `3.4 ms` zero-call resume (`102` tests) |
| **[tuff-edit](https://github.com/shattradingle/tuff-edit)** | Typed Python + `ffmpeg` beat-grid & cut-grid video pipeline with YuNet subject tracking & ASS hooks | `212` tests · `0` lint advisories |
