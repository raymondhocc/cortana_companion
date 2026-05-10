# aicxrr.ai Companion

An intelligent agentic AI voice assistant powered by [LiveKit Agents](https://docs.livekit.io/agents/) and the aicxrr.ai platform.

## Brand Color Palette

### Architected Trust Palette
| Color | Hex | Role |
|-------|-----|------|
| Deep Navy | `#0A192F` | Primary |
| Electric Cyan | `#00D4FF` | Accent |
| Slate Grey | `#708090` | Neutral |
| Soft White | `#F8FAFC` | Text/Contrast |

### Dynamic Intelligence Palette
| Color | Hex | Role |
|-------|-----|------|
| Deep Anthracite | `#121212` | Primary |
| Vibrant Violet | `#8A2BE2` | Secondary |
| Neon Lime | `#CCFF00` | Action |
| Silver Mist | `#E0E0E0` | Secondary Neutral |

## Features

- **Voice AI Agent**: Real-time voice interaction powered by LiveKit
- **Speaker Identification**: Recognizes and remembers speakers using Speechmatics diarization
- **Memory Persistence**: Retains conversation context across sessions via Mem0
- **Avatar Support**: Visual avatar presence via Hedra integration
- **aicxrr.ai Branding**: Styled with the aicxrr.ai color system for Agentic AI

## Getting Started

### Prerequisites

- Python 3.10+
- [uv](https://docs.astral.sh/uv/) package manager
- LiveKit Cloud account with credentials

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/raymondhocc/cortana_companion.git
   cd cortana_companion
   ```

2. Copy the environment template and fill in your credentials:
   ```bash
   cp .env.example .env.local
   ```

3. Install dependencies:
   ```bash
   uv sync
   ```

4. Download required model files:
   ```bash
   uv run src/agent.py download-files
   ```

5. Run in development mode:
   ```bash
   uv run src/agent.py dev
   ```

## Project Structure

```
├── src/
│   ├── agent.py          # Main agent entry point (aicxrr.ai assistant)
│   ├── tools.py           # STT and speaker identification tools
│   └── __init__.py
├── tests/
│   └── test_agent.py      # Agent behavior tests
├── pyproject.toml          # Project configuration
├── Dockerfile              # Container deployment
└── taskfile.yaml           # Task runner configuration
```

## Testing

```bash
uv run pytest -v
```

## Deployment

Deploy to LiveKit Cloud:
```bash
lk agent create
```

## License

MIT License - See [LICENSE](LICENSE) for details.
