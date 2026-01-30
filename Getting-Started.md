# Getting Started

How to navigate the Teaching at Scale system and where to begin.

---

## Choose Your Starting Point

### If you're an Instructional Designer

**Start with:** [curriculum-dev-kit](https://github.com/Baesic-Project-Manager/curriculum-dev-kit)

You want the templates and workflow for building course content:
- Topic outline templates
- Presentation briefs
- Speaker notes specifications
- HTML slide templates
- QA checklists

### If you're Technical

**Start with:** [recording-pipeline](https://github.com/Baesic-Project-Manager/recording-pipeline)

You want the automation scripts:
- GPU-accelerated transcription
- Auto-classification from audio
- YouTube chapter generation
- LMS recap creation
- Promise extraction

### If you're Curious About the Thinking

**Start with:** [[Lessons-Learned]] or the [Conversation Context](https://github.com/Baesic-Project-Manager/teaching-at-scale/blob/main/project-management/CONVERSATION-CONTEXT.md)

You want to understand why this methodology exists and how it evolved.

---

## How the Repos Connect

```
You want to build a course module:

1. PLAN (curriculum-dev-kit)
   │
   │  Content Audit → Research → Brief → Slides + Notes
   │
   └─► Output: Slides and speaker notes ready to teach

2. DELIVER (live teaching)
   │
   │  Present using your materials
   │  Recording captured via OBS
   │
   └─► Output: Raw recording file

3. PROCESS (recording-pipeline)
   │
   │  Recording → Transcript → Chapters → Recap
   │
   └─► Output: 5 derivative assets, ready to publish

4. ITERATE (teaching-at-scale)
   │
   │  Capture lessons, update methodology
   │
   └─► Output: Better process next time
```

---

## The Minimum Viable Workflow

If you're short on time:

1. **Read** [[Four-Phase-Workflow]] (10 min)
2. **Copy** the presentation brief template from curriculum-dev-kit
3. **Complete** the brief for your module
4. **Build** slides and notes following the brief
5. **Record** your session
6. **Run** the recording pipeline
7. **Review** outputs

That's it. The full methodology has more depth, but this gets you started.

---

## Key Concepts

### The Brief-First Principle

> All content decisions are made BEFORE production begins.

The presentation brief locks your slide budget, timing, case studies, and voice/tone. Once locked, follow it. This prevents scope creep and timing disasters.

### One Recording, Multiple Outputs

A single recording session should generate:
- Timestamped transcript (SRT)
- Clean text (filler words removed)
- YouTube chapters
- LMS student recap
- Instructor promise tracking

Don't re-do work that can be computed.

### Phase Gates

Every module goes through four phases:
1. Content Audit
2. Presentation Development
3. Speaker Notes
4. Production

A module doesn't advance until the current phase is complete. Skipping phases degrades quality.

---

## Quick Reference

| I need to... | Go to... |
|--------------|----------|
| Build slides and notes | [curriculum-dev-kit](https://github.com/Baesic-Project-Manager/curriculum-dev-kit) |
| Process a recording | [recording-pipeline](https://github.com/Baesic-Project-Manager/recording-pipeline) |
| Understand the workflow | [[Four-Phase-Workflow]] |
| Learn from experience | [[Lessons-Learned]] |
| Answer a specific question | [[FAQ]] |

---

## Getting Help

### Discussions vs Issues

| Use... | For... |
|--------|--------|
| **[Discussions](https://github.com/Baesic-Project-Manager/teaching-at-scale/discussions)** | Questions, ideas, sharing your implementations |
| **Issues** | Bug reports, documentation errors, specific feature requests |

Each repo has its own Discussions board. Use the one that matches your question:
- [teaching-at-scale Discussions](https://github.com/Baesic-Project-Manager/teaching-at-scale/discussions) — Methodology questions
- [curriculum-dev-kit Discussions](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/discussions) — Template and brief questions
- [recording-pipeline Discussions](https://github.com/Baesic-Project-Manager/recording-pipeline/discussions) — Pipeline and automation questions

---

## See Also

- [[Four-Phase-Workflow]] — The complete methodology
- [[Lessons-Learned]] — What actually works in practice
- [[Setup-Installation]] — Technical setup guides
- [[FAQ]] — Common questions
