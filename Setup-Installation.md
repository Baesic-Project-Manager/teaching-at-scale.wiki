# Setup & Installation

Getting the Teaching at Scale system running on your machine.

---

## Overview

The system has two main components with different requirements:

| Component | Requirements | Setup Complexity |
|-----------|--------------|------------------|
| **curriculum-dev-kit** | Text editor, optionally a local server | Minimal |
| **recording-pipeline** | Python, CUDA GPU, ffmpeg, API keys | Moderate |

You can use curriculum-dev-kit without recording-pipeline (just don't automate post-production), but the pipeline needs the dev kit's outputs to make sense.

---

## Prerequisites

### For All Components

- Git (for version control and wiki access)
- A GitHub account (for accessing repos and Discussions)
- Text editor (VS Code recommended)

### For curriculum-dev-kit

- Markdown editor or text editor
- Optionally: Local HTTP server for HTML slides (Python `http.server` works)
- NotebookLM access (for research phase)
- Gemini access (for research phase)

### For recording-pipeline

| Requirement | Purpose | Notes |
|-------------|---------|-------|
| Python 3.10+ | Runtime | 3.11 recommended |
| NVIDIA GPU | Fast transcription | CUDA toolkit required |
| ffmpeg | Audio extraction | Must be in PATH |
| API key | AI skill execution | Anthropic, MiniMax, or compatible |

---

## curriculum-dev-kit Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Baesic-Project-Manager/curriculum-dev-kit.git
cd curriculum-dev-kit
```

### Step 2: Explore the Templates

The templates are in `templates/`:

```
templates/
├── 01-topic-outline-review.md    # Content audit
├── 02-presentation-brief.md      # The locked brief
├── 03-speaker-notes-spec.md      # Notes format specification
├── 04-speaker-notes-sample.md    # Example notes
├── 05-prompt-templates.md        # Research prompts
├── 06-qa-checklist.md            # Pre-delivery QA
├── component-library.md          # HTML slide components
└── design-system.md              # Visual standards
```

### Step 3: Set Up Your Workspace

Create a working directory for your curriculum:

```bash
mkdir -p my-curriculum/course-1/module-1
```

Copy templates as needed:

```bash
cp templates/02-presentation-brief.md my-curriculum/course-1/module-1/brief.md
```

### Step 4: (Optional) HTML Slides Server

If using the HTML presentation system, serve locally:

```bash
cd my-curriculum/course-1/module-1
python -m http.server 8000
# Open http://localhost:8000/slides.html
```

### Verification

You're set up when you can:
- [ ] View templates in your editor
- [ ] Copy and edit a template file
- [ ] (If using HTML) View slides in browser

---

## recording-pipeline Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Baesic-Project-Manager/recording-pipeline.git
cd recording-pipeline
```

### Step 2: Create Python Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Step 3: Install CUDA Dependencies

faster-whisper requires CUDA. Install PyTorch with CUDA support:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install faster-whisper
```

Verify GPU detection:

```python
import torch
print(torch.cuda.is_available())  # Should print True
print(torch.cuda.get_device_name(0))  # Should print your GPU name
```

### Step 4: Install ffmpeg

**Windows (with Chocolatey):**
```bash
choco install ffmpeg
```

**macOS (with Homebrew):**
```bash
brew install ffmpeg
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt install ffmpeg
```

Verify installation:
```bash
ffmpeg -version
```

### Step 5: Configure Environment Variables

Create a `.env` file or set environment variables:

```bash
# Required
export AI_API_KEY="sk-ant-..."  # Your Anthropic API key

# Optional (these have defaults)
export AI_API_URL="https://api.anthropic.com/v1/messages"
export AI_MODEL="claude-3-5-sonnet-20241022"
export FOLDER_STRUCTURE_PATH="./config/folder_structure.json"
```

### Step 6: Set Up Configuration

Copy and edit the folder structure config:

```bash
cp templates/folder_structure.json config/folder_structure.json
```

Edit `config/folder_structure.json` with your course definitions and paths. See [[Configuration-Reference]] for schema details.

### Step 7: Verify Installation

Run a dry-run test:

```bash
python scripts/run_pipeline.py --help
python scripts/run_pipeline.py test_recording.mkv --dry-run
```

### Verification Checklist

You're set up when:
- [ ] `python --version` shows 3.10+
- [ ] `torch.cuda.is_available()` returns `True`
- [ ] `ffmpeg -version` runs successfully
- [ ] `$AI_API_KEY` is set
- [ ] `config/folder_structure.json` exists with your paths
- [ ] `--dry-run` completes without errors

---

## Common Setup Issues

### "CUDA not available"

**Symptoms:** `torch.cuda.is_available()` returns `False`

**Solutions:**
1. Verify NVIDIA drivers are installed: `nvidia-smi`
2. Reinstall PyTorch with CUDA: `pip install torch --index-url https://download.pytorch.org/whl/cu121`
3. Check CUDA toolkit version matches PyTorch requirements

### "ffmpeg not found"

**Symptoms:** Pipeline fails at audio extraction

**Solutions:**
1. Verify ffmpeg is in PATH: `which ffmpeg` or `where ffmpeg`
2. Set explicit path: `export FFMPEG_PATH=/path/to/ffmpeg`
3. Reinstall ffmpeg and restart terminal

### "Config not found"

**Symptoms:** `FATAL: Folder structure config not found`

**Solutions:**
1. Copy template: `cp templates/folder_structure.json config/folder_structure.json`
2. Or set path: `export FOLDER_STRUCTURE_PATH=/absolute/path/to/config.json`

### "API authentication failed"

**Symptoms:** Skills fail with 401 errors

**Solutions:**
1. Verify API key is set: `echo $AI_API_KEY`
2. Check key is valid (test with curl)
3. Verify API URL matches your provider

---

## Running Without GPU

The pipeline works without a GPU, but transcription is significantly slower.

| Duration | With GPU | Without GPU |
|----------|----------|-------------|
| 1 hour recording | ~10 minutes | ~30-45 minutes |
| 90 min recording | ~15 minutes | ~45-60 minutes |

To force CPU mode:

```bash
export WHISPER_DEVICE=cpu
```

---

## Next Steps

Once setup is complete:

1. **For content development:** Start with [[Getting-Started]] and the [curriculum-dev-kit Templates Guide](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/wiki/Templates-Guide)

2. **For recording processing:** Follow the [Quick-Start](https://github.com/Baesic-Project-Manager/recording-pipeline/wiki/Quick-Start) guide

3. **For understanding the full workflow:** Read [[Four-Phase-Workflow]]

---

## See Also

- [[Ecosystem-Overview]] — How the repos connect
- [[FAQ]] — Common questions
- [recording-pipeline Configuration](https://github.com/Baesic-Project-Manager/recording-pipeline/wiki/Configuration-Reference) — Detailed config options
