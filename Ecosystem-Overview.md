# Ecosystem Overview

How the three Teaching at Scale repositories work together.

---

## The Complete Picture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TEACHING AT SCALE ECOSYSTEM                        │
│                                                                         │
│  ┌───────────────────┐    ┌───────────────────┐    ┌─────────────────┐ │
│  │  curriculum-dev-  │    │   LIVE SESSION    │    │   recording-    │ │
│  │       kit         │ ──►│   (You teach)     │ ──►│    pipeline     │ │
│  │  [PRE-RECORDING]  │    │                   │    │ [POST-RECORDING]│ │
│  └───────────────────┘    └───────────────────┘    └─────────────────┘ │
│          │                                                  │           │
│          ▼                                                  ▼           │
│   Briefs, Slides,                                   Transcripts,        │
│   Speaker Notes                                     Chapters, Recaps    │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│  teaching-at-scale (this wiki)                                          │
│  Philosophy • Methodology • Lessons Learned • Governance                │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## What Each Repo Does

| Repo | Purpose | When to Use |
|------|---------|-------------|
| **[teaching-at-scale](https://github.com/Matticus34/teaching-at-scale)** | Methodology hub — philosophy, workflow documentation, lessons learned | Understanding the "why" behind the system |
| **[curriculum-dev-kit](https://github.com/Baesic-Project-Manager/curriculum-dev-kit)** | Pre-recording content development — templates for briefs, slides, speaker notes | Before you record: building your content |
| **[recording-pipeline](https://github.com/Baesic-Project-Manager/recording-pipeline)** | Post-recording automation — transcription, chapters, recaps | After you record: processing outputs |

---

## Handoff Points

The system has clear boundaries between repos:

### curriculum-dev-kit → Live Session

**What you produce:**
- Locked presentation brief (all content decisions made)
- Finished slides (HTML or PowerPoint)
- Conversational speaker notes (delivery script)

**What happens next:**
- You deliver the session using your prepared materials
- Record the live session (OBS, Zoom, etc.)

### Live Session → recording-pipeline

**What you have:**
- Raw recording file (`.mkv`, `.mp4`, etc.)
- Optionally: course/module metadata

**What the pipeline produces:**
- Timestamped transcript (`.srt`)
- Clean text for AI processing (`_CLEAN.txt`)
- YouTube chapters (`_YT_DESC.txt`)
- Student recap for LMS (`_BB_RECAP.md`)
- Detected promises/commitments (`_PROMISES.json`)

---

## End-to-End Workflow Example

Here's a complete journey from topic to published module:

### Phase 1-2: Content Audit & Research (curriculum-dev-kit)

```
┌─ Use 01-topic-outline-review.md to audit existing content
│
├─ Use 05-prompt-templates.md for research prompts
│  └─ NotebookLM for deep analysis
│  └─ Gemini for practitioner perspectives
│
└─ Output: Research reports, content gaps identified
```

### Phase 3: Brief (curriculum-dev-kit)

```
┌─ Use 02-presentation-brief.md template
│
├─ Lock all content decisions:
│  ├─ Timing calculations (slides = available minutes ÷ 2.5)
│  ├─ Priority rankings (HIGH/MEDIUM/LOW)
│  ├─ Case study selection
│  └─ Voice and tone definition
│
└─ Output: LOCKED brief — no deviations during production
```

### Phase 4: Production (curriculum-dev-kit)

```
┌─ Build slides following the locked brief
│
├─ Write speaker notes using 03-speaker-notes-spec.md
│  └─ Conversational scripts, not bullet points
│  └─ Transition cues between every slide
│
├─ QA check using 06-qa-checklist.md
│
└─ Output: Presentation-ready slides + speaker notes
```

### Live Delivery

```
┌─ Deliver session using speaker notes
│
├─ Record with OBS (or Zoom, etc.)
│
└─ Output: Raw recording file
```

### Post-Production (recording-pipeline)

```
┌─ Drop recording into staging folder
│
├─ Run pipeline:
│  python scripts/run_pipeline.py recording.mkv
│
├─ Pipeline executes:
│  ├─ Classification (identifies course/module)
│  ├─ Transcription (GPU-accelerated via faster-whisper)
│  ├─ YouTube chapters (AI-generated timestamps)
│  ├─ LMS recap (student-facing summary)
│  └─ Promise detection (instructor commitments)
│
└─ Output: 5 files ready for publishing
```

---

## When to Use What

| I want to... | Start here |
|--------------|------------|
| Understand the methodology | [[Four-Phase-Workflow]] |
| Build new course content | [curriculum-dev-kit Getting Started](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/wiki/Getting-Started) |
| Process a recording | [recording-pipeline Quick Start](https://github.com/Baesic-Project-Manager/recording-pipeline/wiki/Quick-Start) |
| See lessons from 50+ modules | [[Lessons-Learned]] |
| Set up the full system | [[Setup-Installation]] |

---

## Key Principles Across All Repos

1. **Brief-First Development** — All content decisions are locked before production begins
2. **Automation for Mechanical Work** — Human effort goes to teaching, not transcription
3. **Transferable Workflows** — Someone else can pick up where you left off
4. **Version Control Everything** — Curriculum, recordings metadata, and outputs

---

## See Also

- [[Getting-Started]] — Quick orientation to the system
- [[FAQ]] — Common questions across all repos
- [[Setup-Installation]] — Technical setup for all components
