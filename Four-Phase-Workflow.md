# The Four-Phase Workflow

The systematic process for transforming source content into deliverable course modules.

---

## Overview

Every module goes through four phases:

```
Phase 1: Content Audit     → What needs to be taught?
Phase 2: Presentation Dev  → How will it be shown?
Phase 3: Speaker Notes     → How will it be taught?
Phase 4: Production        → How will it be delivered and captured?
```

Each phase has defined inputs, outputs, and quality gates. A module doesn't advance until the current phase is complete.

---

## Phase 1: Content Audit

**Purpose:** Understand the source material and identify gaps against learning objectives.

**Time:** 30-60 minutes (rework) or 1-2 hours (new content with research)

### Inputs
- Source content (existing courses, presentations, reference materials)
- Learning objectives (what learners should be able to do)
- Time constraints (module duration, session format)

### Process

1. **Source Review** — Watch/read all materials, take structured notes
2. **Learning Objective Alignment** — Map content to objectives, identify gaps
3. **Topic Outline Creation** — List major topics, subtopics, estimated timing
4. **Gap Analysis** — What's missing? What needs updating?

### Output
- Approved topic outline document
- Gap analysis notes
- Time budget

### Quality Gate
Topic outline reviewed and approved before Phase 2 begins.

---

## Phase 2: Presentation Development

**Purpose:** Create the visual materials for instruction.

**Time:** 2-3 hours

### Inputs
- Approved topic outline from Phase 1
- Branding guidelines
- Slide structure standards

### Process

1. **Slide Structure Planning** — Title, agenda, content slides, activities, summary
2. **Content Development** — One key point per slide, supporting visuals
3. **Visual Design** — Consistent colors, readable fonts, clean layouts
4. **AI-Assisted Drafting** (optional) — Generate drafts, human review required

### Output
- Complete slide deck (HTML or PPTX)
- 40-60 slides typical
- All visuals embedded

### Quality Gate
Slides reviewed for alignment, visual consistency, readability, accessibility.

---

## Phase 3: Speaker Notes

**Purpose:** Create the teaching script that accompanies each slide.

**Time:** 2-3 hours

### Inputs
- Completed slides from Phase 2
- Topic outline from Phase 1
- Target session duration

### Process

1. **Note Structure** — Each slide gets intro, key points, transition, timing
2. **Content Depth** — 200-300 words per slide, enough to teach from
3. **Discussion Questions** — At least 1 per major section
4. **Timing Estimates** — Per-slide, section subtotals, total duration

### Note Structure Per Slide

```
INTRO (1-2 sentences)
- What this slide covers
- Why it matters

KEY POINTS (3-5 bullets)
- Main teaching content
- Examples to mention
- Misconceptions to address

TRANSITION (1 sentence)
- Connection to next slide

TIMING: X minutes
```

### Output
- Complete speaker notes document
- Aligned 1:1 with slides
- Total timing calculated

### Quality Gate
Notes reviewed for completeness, teachability, timing fit.

---

## Phase 4: Production

**Purpose:** Deliver the content and create all derivative assets.

**Time:** Session duration + ~15 min post-production review

### Inputs
- Slides from Phase 2
- Speaker notes from Phase 3
- Recording setup (OBS, camera, mic)

### Process

1. **Pre-Recording** — Test equipment, open materials, start recording
2. **Live Delivery** — Follow speaker notes, engage with questions
3. **Post-Recording** (automated) — Transcription, chapters, recap, promises
4. **Publishing** — Video to YouTube, transcript to archive, announcement to LMS

### Outputs
- Video recording (MKV/MP4)
- Timestamped transcript (SRT)
- Clean text transcript
- YouTube chapters
- LMS announcement
- Extracted follow-up items

### Quality Gate
Module marked PUBLISHED when video accessible, transcript accurate, announcement posted.

---

## Phase Transitions

```
┌─────────────────┐
│   Phase 1       │
│ Content Audit   │
│                 │
│ Output: Outline │
└────────┬────────┘
         │ Outline approved?
         ▼
┌─────────────────┐
│   Phase 2       │
│ Presentation    │
│                 │
│ Output: Slides  │
└────────┬────────┘
         │ Slides reviewed?
         ▼
┌─────────────────┐
│   Phase 3       │
│ Speaker Notes   │
│                 │
│ Output: Notes   │
└────────┬────────┘
         │ Notes complete?
         ▼
┌─────────────────┐
│   Phase 4       │
│ Production      │
│                 │
│ Output: Assets  │
└─────────────────┘
```

**Key rule:** Don't skip phases. Rushing to recording without solid notes creates inconsistent delivery. Rushing to slides without outline approval creates rework.

---

## Common Failure Modes

| Failure | Symptom | Fix |
|---------|---------|-----|
| Skipping Phase 1 | Slides don't cover objectives | Enforce outline approval |
| Rushing Phase 2 | Visual inconsistency | Use templates |
| Thin Phase 3 | Unprepared delivery, dead air | Min word counts |
| Manual Phase 4 | Post-production backlog | Automate pipeline |

---

## For Full Implementation

The detailed templates and tools for this workflow are in [curriculum-dev-kit](https://github.com/Baesic-Project-Manager/curriculum-dev-kit).

---

## See Also

- [[Getting-Started]] — Where to begin
- [[Lessons-Learned]] — What works in practice
- [[FAQ]] — Common questions
