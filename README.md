# QuLSI – Quantized Local Superintelligence

[![CI](https://github.com/StefanRohringer/QuLSI/actions/workflows/ci.yml/badge.svg)](https://github.com/StefanRohringer/QuLSI/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**🇬🇧 English** · [🇩🇪 Vollständige deutsche Dokumentation (`README.de.md`)](README.de.md)

QuLSI is a **self-hosted AI assistant** designed to run entirely on your own hardware. It combines a local LLM (default: Bonsai-27B, swappable via `config/litellm.yaml`), structured memory (people, calendar, tasks, projects, timeline), cameras, voice, and sandboxed MCP connectors whose permissions the model cannot escalate. Sensitive actions such as sending email or unlocking a door always require explicit approval on your phone.

![QuLSI app demo: conversation, approval flow, and memory](docs/demo.gif)

*Note: The demo GIF uses `runtime/fake-llm` without a GPU. The app, core, tools, PIN approvals, and memory are real; only the phrasing is rule-based.*

---

## Architecture

```text
USER EXPERIENCE   QuLSI Web/Mobile App   Voice   Open WebUI   Home Assistant
                                    │
QuLSI CORE        Agent Runtime ── Model Router ── Policy Engine ── Event Bus
                                    │                  │
MEMORY            PostgreSQL (facts/timeline/graph) · Qdrant (vectors) · Object Storage
CONNECTORS        home_assistant, calendar, mail, files, web, vision,
                  google, microsoft, nas, browser  ──► Egress Proxy ──► Internet
MODELS            LiteLLM (qulsi-klein, bonsai-fast, bonsai-think, bonsai-vision, embed)
```

- **Core (`core/qulsi_core/`):** Agent loop, model router, manifest-driven policy engine, connector hub, event bus, proactive background agents, and FastAPI/web UI.
- **Memory:** 4-layer memory (episodic timeline, semantic cards, preferences/habits, projects) plus AES-256-GCM portable **Memchip** backup/import.
- **Connectors (`connectors/`):** Each runs as its own isolated MCP server container with a declarative `manifest.yaml` (`capabilities`, `network.allowed`, `permissions: low/medium/high`, `untrusted`).
- **Egress Proxy (`egress/`):** Only path to the internet; enforces manifest allowlists, rate limits, logging, and automatic quarantine on repeated violations.

## Security Model

- **3 isolated Docker zones:** AI runtime (`zone-ai`) and core/databases (`zone-agent`) have no internet access; connectors (`zone-connectors`) can only exit through the egress proxy.
- **Least privilege & integrity:** Separate PostgreSQL role per connector, Ed25519-signed connector directories, `age`-encrypted secret vault (`tresor/`), short-lived OAuth tokens, and prompt-injection taint tracking across turns.
- **Host & container hardening:** Non-root user (`10001`), read-only root filesystems, `cap_drop: ALL`, `no-new-privileges`, Seccomp enabled, and LUKS2 (AES-256-XTS + optional TPM unlock) for persistent box data.

## Tested vs. Not Yet Verified (Honest Status)

| Area | Status |
| --- | --- |
| Core, Router, Policy Engine, Hub, Approvals, Event Bus, Web App, Memory | Verified: **319 unit tests** (CI-tested with real PostgreSQL) + **57 E2E tests** in Docker test stack |
| Security zones, egress allowlist, container hardening | Verified in Docker test stack |
| Bonsai-27B, Qwen3-1.7B, embeddings, Qwen3-TTS / Chatterbox (RunPod 24 GB) | Daily use from mobile web app |
| Google / Microsoft / IMAP / Home Assistant connectors | Tested with mocks / fake servers (real accounts not yet verified) |
| Vision models (OWLv2 / YOLO-World + SigLIP), Whisper, Piper | Pipeline tested with stubs; GPU models not yet verified |
| Full self-hosted box deployment | Tested in Docker test stack only, not yet on a dedicated physical box |

## Quickstart (Test Stack Without a GPU)

```bash
git clone https://github.com/StefanRohringer/QuLSI.git
cd QuLSI
scripts/test-stack.sh          # builds stack with fake-llm, runs unit + E2E tests
scripts/test-stack.sh --down   # stops stack and removes test data
```

For full hardware requirements, RunPod setup (`runpod/ANLEITUNG.md`), LUKS2 encryption, background agents, connector authoring, and complete details, see the **[German README (`README.de.md`)](README.de.md)**.

## License

Core code is licensed under **[MIT](LICENSE)**. Optional/external components retain their own licenses (notably **Piper `piper-tts` >= 1.3** is GPL-3.0-or-later, pretrained **openWakeWord** models are CC BY-NC-SA 4.0, and **SearXNG** / optional **ultralytics YOLO-World** are AGPL-3.0). See the license table in [README.de.md](README.de.md#lizenz).
