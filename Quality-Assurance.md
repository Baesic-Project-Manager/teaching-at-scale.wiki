# Quality Assurance

Quality gates and checklists for each phase of the workflow.

---

## Overview

Quality assurance happens at four checkpoints:

```
Phase 1       Phase 2       Phase 3       Phase 4
Content Audit → Research → Brief → Production
    │            │           │          │
    ▼            ▼           ▼          ▼
  Gate 1      Gate 2      Gate 3     Gate 4
```

Each gate has specific criteria. Don't proceed to the next phase until you pass the current gate.

---

## Gate 1: Content Audit Complete

**When:** After completing Phase 1 (Content Audit / Topic Outline Review)

### Checklist

- [ ] All existing content has been reviewed
- [ ] Content gaps are identified and documented
- [ ] Outdated material is flagged for update or removal
- [ ] Source materials are collected and accessible
- [ ] Rework vs. new content path is decided

### Quality Criteria

| Criterion | Pass | Fail |
|-----------|------|------|
| Coverage audit | All modules/topics reviewed | Incomplete review |
| Gap analysis | Gaps documented with specifics | "Some gaps exist" |
| Source quality | Primary sources identified | Only secondary sources |
| Path decision | Clear rework or new content decision | "We'll figure it out" |

### Common Issues at Gate 1

- Skipping the audit because "I know this content"
- Not checking sources for currency (outdated statistics, changed tools)
- Incomplete gap identification leading to Phase 4 surprises

---

## Gate 2: Research Complete

**When:** After completing Phase 2 (Research) — skip if reworking existing content

### Checklist

- [ ] NotebookLM reports generated for all major topics
- [ ] Gemini/external reports gathered for practitioner perspectives
- [ ] Research gaps from Phase 1 are addressed
- [ ] Key statistics and data points are sourced
- [ ] Conflicting information is resolved or noted

### Quality Criteria

| Criterion | Pass | Fail |
|-----------|------|------|
| Depth | Multiple sources per major topic | Single source per topic |
| Balance | Academic + practitioner perspectives | One perspective only |
| Currency | Data from last 2-3 years | Outdated statistics |
| Documentation | Sources are traceable | "I read it somewhere" |

### Research Quality Rubric

| Rating | Description |
|--------|-------------|
| **Excellent** | 4+ sources per topic, conflicting views addressed, all claims sourced |
| **Adequate** | 2-3 sources per topic, major claims sourced |
| **Insufficient** | Single source per topic, unsourced claims |

### Common Issues at Gate 2

- Over-researching (diminishing returns after 4-5 quality sources)
- Under-researching due to time pressure
- Not documenting sources, leading to attribution problems later

---

## Gate 3: Brief Locked

**When:** After completing Phase 3 (Presentation Development Brief)

### Checklist

- [ ] Timing calculations are complete and realistic
- [ ] Slide budget is calculated from timing (not guessed)
- [ ] All topics have priority rankings (HIGH/MEDIUM/LOW)
- [ ] Allocations sum to slide budget (verify math)
- [ ] Case study is selected and justified
- [ ] Voice and tone are defined with examples
- [ ] Mandatory elements are listed with placements
- [ ] Brief is marked as LOCKED

### Quality Criteria

| Criterion | Pass | Fail |
|-----------|------|------|
| Timing math | Allocations sum correctly | Math errors |
| Priority clarity | Every topic ranked | "All topics are important" |
| Case study fit | Justified for audience and concepts | "I like this example" |
| Voice definition | Examples of DO/AVOID | Generic description |

### Brief Quality Rubric

| Rating | Description |
|--------|-------------|
| **Excellent** | All fields complete, timing verified, voice examples clear |
| **Adequate** | Required fields complete, minor timing discrepancies |
| **Insufficient** | Missing fields, math errors, no voice definition |

### The Locked Brief Test

Can someone else build slides from your brief without asking you questions?

- **Yes** → Brief is sufficient
- **No** → Brief needs more detail

### Common Issues at Gate 3

- Timing math errors (allocations don't sum to budget)
- Vague priority rankings ("everything is high priority")
- Missing voice/tone definition leading to inconsistent content
- Not actually locking — continuing to change the brief during production

---

## Gate 4: Production Complete

**When:** After completing Phase 4 (Slides + Speaker Notes)

### Slides Checklist

- [ ] Slide count matches brief allocation
- [ ] HIGH priority topics have adequate coverage
- [ ] LOW priority topics are not over-covered
- [ ] Visual consistency follows design system
- [ ] No orphan slides (single slide for multi-slide topics)
- [ ] Sources are attributed appropriately

### Speaker Notes Checklist

- [ ] Document header is complete
- [ ] Every slide has notes with time allocation
- [ ] Voice is consistent and conversational
- [ ] Transitions exist between every slide
- [ ] Key takeaways are actionable
- [ ] Timing summary table is included and verified
- [ ] Total time matches session duration

### Quality Criteria

| Criterion | Pass | Fail |
|-----------|------|------|
| Brief adherence | Follows locked brief | Deviated without documentation |
| Time coverage | Notes sum to session duration | Major timing gaps |
| Transferability | Another instructor could deliver | Only author can present |
| Voice consistency | Same voice throughout | Tone shifts mid-presentation |

### Production Quality Rubric

**Slides:**

| Rating | Description |
|--------|-------------|
| **Excellent** | Matches brief exactly, consistent design, clear visual hierarchy |
| **Adequate** | Minor deviations from brief, mostly consistent |
| **Insufficient** | Major deviations, inconsistent design, unclear structure |

**Speaker Notes:**

| Rating | Description |
|--------|-------------|
| **Excellent** | Conversational throughout, all transitions present, timing verified |
| **Adequate** | Mostly conversational, most transitions, minor timing issues |
| **Insufficient** | Bullet points, missing transitions, timing doesn't add up |

### The Substitution Test

Could a qualified instructor who hasn't seen this content deliver it using your slides and notes?

- **Confidently yes** → Production complete
- **With some difficulty** → Notes need more detail
- **No** → Rewrite notes as delivery scripts

### Common Issues at Gate 4

- Scope creep ("just one more slide")
- Bullet point notes instead of delivery scripts
- Missing transitions causing abrupt topic changes
- Timing doesn't add up (realized during delivery)

---

## Pre-Delivery QA Checklist

Run this checklist the day before you present.

### Technical

- [ ] Slides open correctly in presentation mode
- [ ] All links work (if clicking during presentation)
- [ ] Fonts render correctly
- [ ] Images are high quality (not pixelated)
- [ ] Backup copy exists

### Content

- [ ] No typos in visible slide text
- [ ] Data and statistics are current
- [ ] Sources are attributed
- [ ] Examples are appropriate for audience

### Timing

- [ ] Total presentation time fits session
- [ ] Activities have time allocated
- [ ] Buffer exists for questions/issues
- [ ] Speaker notes timing was re-verified

### Delivery

- [ ] Speaker notes are accessible during presentation
- [ ] Key talking points are highlighted/marked
- [ ] Transitions are clear
- [ ] Closing and next session preview are prepared

---

## Post-Delivery Review

After delivery, capture lessons for next time.

### Timing Accuracy

| Planned | Actual | Notes |
|---------|--------|-------|
| Opening: 5 min | ___ min | |
| Section 1: X min | ___ min | |
| Section 2: X min | ___ min | |
| Closing: 3 min | ___ min | |

### What Worked

-
-
-

### What to Adjust

| Issue | Fix for Next Time |
|-------|-------------------|
| | |
| | |

### Questions Received

Capture for FAQ or future content:

-
-

---

## Evaluation Rubrics Summary

### Slides Rubric

| Criterion | Excellent (3) | Adequate (2) | Insufficient (1) |
|-----------|---------------|--------------|------------------|
| Brief adherence | Exact match | Minor deviations | Major deviations |
| Visual consistency | Perfect design system | Mostly consistent | Inconsistent |
| Content density | Optimal (not crowded) | Slightly dense | Overcrowded |
| Structure | Clear hierarchy | Adequate structure | Confusing |

### Speaker Notes Rubric

| Criterion | Excellent (3) | Adequate (2) | Insufficient (1) |
|-----------|---------------|--------------|------------------|
| Voice/tone | Conversational throughout | Mostly conversational | Robotic/bullet points |
| Transitions | All present, natural | Most present | Missing or abrupt |
| Timing accuracy | Sums correctly | Minor discrepancies | Major errors |
| Transferability | Anyone could deliver | Needs some context | Only author can use |

### Recording/Post-Production Rubric

| Criterion | Excellent (3) | Adequate (2) | Insufficient (1) |
|-----------|---------------|--------------|------------------|
| Audio quality | Clear, no issues | Minor background noise | Distracting issues |
| Transcript accuracy | >95% accurate | 90-95% accurate | <90% accurate |
| Chapter quality | Logical, well-timed | Mostly logical | Confusing or sparse |
| Recap usefulness | Students find helpful | Adequate summary | Missing key content |

---

## See Also

- [[Four-Phase-Workflow]] — The complete methodology
- [[Scaling-Multiple-Instructors]] — Quality across teams
- [06-qa-checklist.md](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/blob/master/templates/06-qa-checklist.md) — Detailed QA checklist template
