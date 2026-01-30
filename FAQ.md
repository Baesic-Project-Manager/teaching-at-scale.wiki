# FAQ

Common questions about the Teaching at Scale methodology.

---

## General Questions

### What is Teaching at Scale?

A methodology for developing and delivering professional certificate programs using structured workflows and automation. It consists of:

- **curriculum-dev-kit** — Templates and processes for building course content (before you record)
- **recording-pipeline** — Automation for post-production (after you record)
- **teaching-at-scale** — Philosophy, governance, and lessons learned (this repo)

### Who is this for?

- Instructional designers building course content
- Educators delivering live remote sessions
- Anyone processing multiple recordings into derivative assets
- Teams who need repeatable, transferable workflows

### What scale does this assume?

The methodology was developed for:
- 50+ modules
- 100+ recordings
- Multiple concurrent cohorts
- Multiple courses/programs

It's overkill for a single workshop but essential when you're delivering at volume.

---

## Methodology Questions

### Do I really need all four phases?

**For new content:** Yes. Skipping phases leads to structural problems and rework.

**For updates/rework:** You can use a shortened path (Content Audit → Brief → Production).

**For deep expertise:** You can skip research, but still complete the brief.

### Why is the brief so important?

The brief locks all content decisions BEFORE production:
- Slide budget
- Timing allocations
- Case study selection
- Voice and tone

Without it, you'll face scope creep ("just one more slide") and timing disasters.

### Can I use PowerPoint instead of HTML?

Yes, but you lose:
- Version control (HTML is text)
- Design system enforcement
- Component consistency

The templates and methodology still apply regardless of slide format.

---

## Technical Questions

### Where are the setup instructions?

See [[Setup-Installation]] for complete setup guides for both curriculum-dev-kit and recording-pipeline, including prerequisites, step-by-step installation, and troubleshooting.

### Can I use the system without a GPU?

Yes, but recording-pipeline transcription will be slower (~30-45 min for a 1-hour recording instead of ~10 min). curriculum-dev-kit has no GPU requirement.

### Can I use different AI providers?

Yes. The pipeline supports Anthropic-compatible APIs (Claude, MiniMax, etc.). See [[Setup-Installation]] for configuration details.

---

## Workflow Questions

### How long does it take to build a module?

| Phase | Time |
|-------|------|
| Content Audit | 30-60 min |
| Research (if new) | 2-4 hours |
| Brief | 2-3 hours |
| Slides | 2-3 hours |
| Speaker Notes | 2-3 hours |
| Recording + Post | Session time + 15 min review |

**Total for rework:** 6-8 hours
**Total for new content:** 10-14 hours

### What if I'm short on time?

Minimum viable workflow:
1. Complete the presentation brief (non-negotiable)
2. Build slides following the brief
3. Write speaker notes
4. Record and process

You lose research depth but maintain structural integrity.

### How do I handle multiple cohorts?

- Use version control (git) for curriculum
- Tag versions by cohort
- Track what changed between deliveries
- Keep recordings organized by cohort

---

## Content Questions

### How many slides for a 90-minute session?

Calculate backwards:
```
90 min total
- 15 min activities
- 10 min discussion
- 5 min buffer
= 60 min presentation

60 min ÷ 2.5 min/slide = 24 slides maximum
```

### Should speaker notes be bullet points or full scripts?

**Full conversational scripts.** Write as you would speak. Bullet points don't help delivery—they're outlines, not scripts.

### How do I handle content that ages quickly?

- Focus on principles over specific tools
- Add "last updated" dates to time-sensitive content
- Design slides for easy updates (separate example slides from concept slides)

---

## Recording Questions

### What recording software works best?

OBS Studio is recommended because:
- Free and open source
- Advanced Scene Switcher plugin enables automation triggers
- Can stream to YouTube while recording locally
- Reliable crash recovery (MKV format)

### What if a recording fails?

The pipeline has failure recovery:
- Job tickets track progress through each step
- Delete the job ticket and rerun to reprocess
- Use `--skip-transcribe` to skip completed transcription

### How do I handle recordings without clear verbal announcements?

If auto-classification fails:
- Use manual metadata: `--course COURSE1 --module M2`
- Or answer the classification prompt when confidence is low

---

## Scaling Questions

### Can multiple people use this system?

Yes. The templates and workflows are designed to transfer:
- Speaker notes enable substitute instruction
- Briefs document all content decisions
- Everything is version controlled

### How do I onboard a new instructor?

1. Share this wiki
2. Walk through one module using the full workflow
3. Have them build one module with feedback
4. Review their brief before they build slides

### What about localization or adaptation?

The workflow handles this well:
- Phase 1 (Content Audit) identifies what needs updating
- Brief captures adaptation decisions
- Version control tracks changes from source

---

## Getting Help

### When should I use Discussions vs Issues?

| Use... | For... |
|--------|--------|
| **Discussions** | Questions, ideas, sharing your implementations, general conversation |
| **Issues** | Bug reports, specific feature requests, documentation errors |

Each repo has its own Discussions board for questions specific to that component.

---

## See Also

- [[Getting-Started]] — Where to begin
- [[Setup-Installation]] — Technical setup guides
- [[Four-Phase-Workflow]] — The complete methodology
- [[Lessons-Learned]] — What works in practice
- [[Ecosystem-Overview]] — How the repos connect
