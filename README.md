# Local AI Agent

A work-in-progress, open-source local assistant for the home. The goal is a
voice assistant that speaks **Marathi and English**, controls devices through
**Home Assistant**, helps with email (drafts only), and shows an animated face
on a spare screen. It is being built on a desktop GPU first, with a
**Jetson Orin Nano** port planned.

The default persona is "Sasha", but it is **renamable**: the name, pronouns,
wake word, voice and languages all come from
[`AI_Agent/config/assistant.yaml`](AI_Agent/config/assistant.yaml). None of it
is hard-coded.

> **Status: Phase 0 done except the real-light gate; Phase 1 in progress.** Today it is a text-only CLI with
> an Ollama LLM, Home Assistant tools and per-request telemetry. The real-light
> test is still waiting for Home Assistant in Docker. There is no voice, face or
> Marathi support yet; see the roadmap.

## The idea: one brain, many devices

One **brain server** runs the LLM, speech models, tools, memory and permissions.
Small **satellite apps** on each device (laptops, PCs, a MacBook, the TV, a
Jetson) will handle wake word, mic, speaker and face, and talk to the brain over
home Wi-Fi. For now the brain is a laptop with an 8 GB GPU and everything runs on
that one machine; satellites are not built yet.

Planned product pieces:

- a **main window** with an animated face you talk to;
- **bots**: several named bots, each with its own model, instructions and
  connectors, each in its own chat;
- **settings with connectors**: how the assistant reaches tools. Home Assistant
  is built in. The plan is to support Model Context Protocol (MCP) servers so
  other connectors can be added. Gmail and Calendar stay drafts-only and
  read-only.

## Architecture

```mermaid
flowchart LR
    MIC[Mic + VAD] --> WAKE[Wake word] --> SPK[Speaker ID] --> STT[Speech to text]
    STT -->|mr| T1[Marathi to English]
    STT -->|en| LLM
    T1 --> LLM[Local LLM + tools]
    STT -.->|Marathi fast path| HA
    LLM <--> HA[Home Assistant]
    LLM <--> G[Gmail drafts / Calendar read]
    LLM -->|mr| T2[English to Marathi] --> TTS
    LLM -->|en| TTS[Text to speech]
    TTS --> SPKR[Speaker]
    LLM -.-> FACE[Avatar over WebSocket]
```

This is the voice loop on the brain (only the LLM and Home Assistant parts exist
today). Every stage sits behind a `typing.Protocol` in `AI_Agent/src/sasha/pipeline/`,
so models are swapped through hardware profiles (`config/profiles/pc.yaml`,
`jetson-orin-nano.yaml`) rather than code changes. Every request writes one JSON
line to `Data/logs/telemetry/` with per-stage latency, model versions, RAM/VRAM
and success.

## Roadmap

Each phase ends at a gate; the next one starts only when it passes, except
Phase 1, which started early on the owner's instruction while the Phase 0
real-light gate stays open (it must pass before the v0.1 release).

| Phase | What | State |
| --- | --- | --- |
| 0 | Text CLI, Ollama LLM, Home Assistant tool, telemetry | Done, except the real-light test |
| 1 | Brain server, window with face, bots, connectors, English voice | In progress |
| 2 | Marathi: IndicConformer, IndicTrans2, Indic Parler-TTS, fast path | Planned |
| 3 | Speaker ID and permissions, pets, camera | Planned |
| 4 | Gmail drafts, calendar, MCP connectors | Planned |
| 5 | Satellites on other devices, wake-word arbitration | Planned |
| 6 | Jetson Orin Nano port and backup brain | Planned |
| Later | 3D avatar, robot body | Ideas |

Details are in [`AI_reference/plan.md`](AI_reference/plan.md).
Alexa and Meta devices are closed platforms where audio or text would pass
through the vendor's cloud, so they are optional, later, and never part of the core.

## Privacy

**Today:**

- Everything runs locally on Ollama.
- Only `light`, `switch`, `fan`, `scene` and `media_player` can be controlled.
  Locks and alarms are refused in code.
- Device names and other fetched text are wrapped as untrusted data.
- Secrets live in `.env` and are never committed.

**Planned:**

- Audio is processed only after the wake word and is not saved by default.
- Sensitive actions need a spoken confirmation.

**Voice ID is convenience, not security.** It can be fooled by a recording or a
similar voice. Don't rely on it to guard anything that matters.

## Limitations

- No voice, face or Marathi yet. Marathi quality is untested.
- Model choices are measured on one laptop so far (8 GB GPU); the Jetson's 8 GB
  shared memory may not fit the full stack.
- Some device integrations (cloud-based lights) can lag or break.

## Quick start (Phase 0)

Requirements: Ubuntu 22.04 or 24.04 (or WSL2), Python 3.10, [uv](https://docs.astral.sh/uv/),
[Ollama](https://ollama.com/download/linux).

```bash
git clone https://github.com/abhinav-baroorkar/ai_agent.git && cd ai_agent
source AI_Agent/scripts/env.sh   # keeps the venv, uv and Hugging Face caches and temp files in Dependencies/; Ollama keeps its own model store
cp .env.example .env              # add HA_URL / HA_TOKEN for Home Assistant
cd AI_Agent
uv sync
uv run python scripts/download_models.py   # ollama pull for the profile's model
uv run sasha doctor                        # check Ollama + Home Assistant
uv run sasha chat --timing                 # talk to it
```

Use `--profile jetson-orin-nano` (or `SASHA_PROFILE`) to pick another profile,
and `chat --small` to run the profile's smaller comparison model.

### The app window (optional)

`uv run sasha window` opens the assistant in a window. With the optional `app` extra
(`uv sync --extra app`) that is the assistant's own window (Qt); without it, a Chrome
app window. On Ubuntu the `app` extra also needs one system package, which Qt 6.5+
needs for X11:

```bash
sudo apt install libxcb-cursor0
```

Without it the app window can't start; `sasha window` then opens the Chrome window
instead and says why, and `uv run sasha doctor` shows the missing package.

### Rename the assistant

Edit `AI_Agent/config/assistant.yaml` (`name`, `pronouns`, `wake_word`, `voice`,
`languages`), or point `SASHA_ASSISTANT_CONFIG` at your own copy.

## Home Assistant safety

The LLM sees only three tools: `list_devices`, `get_state`, `call_service`.
They are limited to the domains and services in
[`config/tools.yaml`](AI_Agent/config/tools.yaml), with an optional entity
allowlist. Locks, alarms and anything unlisted can't be touched.

## Repository layout

| Folder | Contents |
| --- | --- |
| `AI_Agent/` | Code (`src/sasha/`), tests, config, bench, docker, scripts |
| `AI_reference/` | Plan, decisions, devlog, research notes |
| `User_reference/`, `Dependencies/`, `Data/` | Local only, git-ignored |

## Development

```bash
cd AI_Agent
uv run ruff check . && uv run ruff format --check . && uv run mypy && uv run pytest
```

Conventional commits and feature branches, reviewed locally, then merged into `main`. Max 400 lines per file.

## Models and licenses

Model weights are downloaded by script and never committed.

| Model | Used for | License |
| --- | --- | --- |
| Qwen3 8B / 4B (via Ollama) | LLM | Apache-2.0 |
| `qwen3.5:9b` (via Ollama, the laptop default) | LLM | Apache-2.0 (as printed by `ollama show`) |
| Whisper small weights (via faster-whisper) | English speech-to-text | MIT |
| Kokoro-82M weights (official `onnx-community/Kokoro-82M-v1.0-ONNX`, pinned to a commit) | English text-to-speech | Apache-2.0 |

Software the voice stages depend on:

| Package | Used for | License |
| --- | --- | --- |
| faster-whisper | Speech-to-text runner | MIT |
| CTranslate2 | Inference engine under faster-whisper | MIT |
| onnxruntime | Runs Kokoro | MIT |
| kokoro-onnx | Kokoro runner | MIT |
| phonemizer | Text to phonemes (optional `voice` extra only) | GPL-3.0+ |
| espeak-ng via espeakng-loader | Text to phonemes (optional `voice` extra only) | GPL-3.0 |
| NVIDIA CUDA runtime wheels | GPU speech-to-text (optional GPU extra only) | NVIDIA license |
| PyAV (`av`, bundles FFmpeg) | Audio decoding under faster-whisper | BSD-3-Clause; bundled FFmpeg libraries LGPL (optional `voice` extra only; exact FFmpeg licence in the wheel not verified) |
| huggingface-hub | Model download | Apache-2.0 |
| tokenizers | Text tokenising under faster-whisper | Apache-2.0 |
| numpy | Array maths | BSD-3-Clause |

The two GPL packages are never vendored or committed; they are installed only if you
choose the optional `voice` extra.


Software the brain server depends on:

| Package | Used for | License |
| --- | --- | --- |
| fastapi | Brain server | MIT |
| uvicorn | Runs the server | BSD-3-Clause |
| websockets | WebSocket support | BSD-3-Clause |
| starlette (via fastapi) | Web framework under fastapi | BSD-3-Clause |
| opentelemetry-api (via fastapi) | API only, no network | Apache-2.0 |
| jeepney | Tray icon over D-Bus for the wake word listener (optional `listener` extra only) | MIT |
| PySide6 (Qt 6, Qt WebEngine) | The assistant's own window, an app shell around the web UI (optional `app` extra only; about 673 MB installed, `uv sync --extra app`; without it `sasha window` uses Chrome) | LGPL-3.0 (dynamically linked wheels) |

More rows get added as models land (openWakeWord,
IndicConformer, IndicTrans2, Indic Parler-TTS).

## License

[Apache-2.0](LICENSE)
