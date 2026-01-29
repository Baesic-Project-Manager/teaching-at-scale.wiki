# Scaling to Multiple Instructors

How to maintain quality and consistency when more than one person delivers content.

---

## Overview

The Teaching at Scale system is designed for transferability. The key artifacts — locked briefs and conversational speaker notes — enable:

- Multiple instructors delivering the same module
- Substitute instruction without quality loss
- Instructor onboarding without shadowing every session
- Consistent voice across a program

---

## Version Control Workflow

### Repository Structure

```
curriculum/
├── course-1/
│   ├── module-1/
│   │   ├── brief.md              # Locked brief
│   │   ├── slides.html           # Presentation
│   │   ├── speaker-notes.md      # Delivery script
│   │   └── assets/               # Images, etc.
│   ├── module-2/
│   └── ...
├── course-2/
└── shared/
    ├── design-system.md
    └── voice-guide.md
```

### Branching Strategy

```
main                    # Production-ready content
├── dev                 # Work in progress
│   ├── feature/new-module-5     # New content
│   └── fix/module-3-timing      # Corrections
└── cohort/fall-2025    # Cohort-specific versions
```

### Commit Practices

**Good commit messages:**
```
Add C2M3 brief - locked

Update C1M5 speaker notes for timing
- Adjusted Section 2 from 15 to 12 minutes
- Added transition between slides 8-9

Fix typo in C3M1 slide 14
```

**Bad commit messages:**
```
updates
fixed stuff
WIP
```

### Pull Request Workflow

1. Create branch from `dev`
2. Make changes
3. Self-review against quality gates
4. Open PR with description of changes
5. Peer review (another instructor or designer)
6. Merge to `dev`
7. Merge `dev` to `main` for delivery

---

## Instructor Handoff Process

### Scenario: Primary Instructor Unavailable

When the instructor who developed a module can't deliver it:

#### Step 1: Review Materials (30-60 min)

The substitute should:
- [ ] Read the locked brief completely
- [ ] Read all speaker notes
- [ ] Run through slides once
- [ ] Note any questions

#### Step 2: Brief the Substitute

Original instructor provides:
- Context not in the documents
- Audience-specific notes
- Common questions and answers
- Timing adjustments from past deliveries

#### Step 3: Practice Run (Optional)

For high-stakes sessions:
- Record a dry run
- Review for timing and flow
- Identify any unclear transitions

#### Step 4: Post-Delivery Debrief

Substitute documents:
- What worked
- What needed clarification
- Timing actuals vs. planned
- Questions received

---

## Using Speaker Notes for Substitution

### Why Conversational Notes Matter

**Bullet point notes:**
```
- Goals vs scope
- Goals = outcomes
- Scope = boundaries
- Example: checkout redesign
```

A substitute instructor sees this and thinks: "What do I actually say?"

**Conversational notes:**
```
"This is one of the most fundamental distinctions in planning,
and it's one that people confuse constantly. I've seen experienced
project managers mix these up.

Goals define the 'what' and 'why.' What are you trying to achieve?
Why does it matter? Goals are about outcomes and value.

Scope defines the 'how' and 'boundaries.' What work will you do?
What won't you do? Scope is about activities and deliverables..."
```

A substitute instructor can deliver this directly or adapt slightly to their voice.

### The Substitution Test

Ask yourself: *Could a qualified instructor who hasn't seen this content deliver it using these materials?*

- **Confidently yes** → Materials are ready
- **With some difficulty** → Add more detail to notes
- **No** → Rewrite as delivery scripts

### What Makes Notes Substitutable

| Element | Helps Substitution |
|---------|-------------------|
| Full sentences | Can be read as-is |
| Time allocations | Substitute knows pacing |
| Transition cues | Flow is explicit |
| Key takeaways | Important points are marked |
| Examples with specifics | No need to invent details |

---

## Maintaining Consistency Across Instructors

### Voice Guide

Create a shared voice guide that defines:

**Tone characteristics:**
- Professional but approachable
- Colleague sharing expertise, not lecturer talking down
- Honest about limitations
- Specific, not vague

**Do/Avoid examples:**

| Situation | Do | Avoid |
|-----------|-----|-------|
| Introducing a concept | "Let me start with a number that should get your attention..." | "This slide shows that..." |
| Acknowledging complexity | "This sounds straightforward, but here's where it gets tricky..." | "This is easy." |
| Making claims | "Projects with planning are 2.5x more likely to succeed." | "Research shows planning helps." |

### Design System Enforcement

If using HTML slides:
- All instructors use the same CSS
- Component library defines standard elements
- No custom styling without approval

If using PowerPoint:
- Master template is locked
- Custom slides require review
- Color palette and fonts are specified

### Regular Calibration

**Quarterly review:**
- Review a sample module from each instructor
- Check for voice drift
- Update shared guidelines
- Address inconsistencies

**Peer observation:**
- Instructors observe each other (live or recorded)
- Share feedback on delivery
- Identify best practices to adopt

---

## Onboarding New Instructors

### Week 1: Orientation

| Day | Activity |
|-----|----------|
| 1 | Read this wiki, especially [[Four-Phase-Workflow]] |
| 2 | Read voice guide and design system |
| 3 | Shadow a live session (or watch recording) |
| 4 | Review 2-3 complete modules (brief + slides + notes) |
| 5 | Q&A with experienced instructor |

### Week 2: Guided Production

| Day | Activity |
|-----|----------|
| 1-2 | Complete Phase 1-2 for assigned module |
| 3 | Write brief, get feedback before locking |
| 4 | Build slides following locked brief |
| 5 | Write speaker notes, peer review |

### Week 3: First Delivery

- Deliver assigned module to live audience
- Experienced instructor observes (if possible)
- Post-delivery debrief
- Document lessons learned

### Ongoing

- First 3 deliveries: Get feedback on at least one
- First quarter: Monthly check-in on quality
- Ongoing: Quarterly calibration with all instructors

---

## Common Scaling Challenges

### Challenge: Voice Drift

**Symptom:** Different instructors sound noticeably different
**Solution:**
- Strengthen voice guide with more examples
- Peer review before delivery
- Periodic calibration sessions

### Challenge: Undocumented Changes

**Symptom:** Instructor makes "improvements" not in the materials
**Solution:**
- Require all changes go through version control
- Post-delivery review captures changes
- Update source materials with validated improvements

### Challenge: Quality Inconsistency

**Symptom:** Some instructors skip quality gates
**Solution:**
- Make gates explicit and mandatory
- Require peer review before delivery
- Track quality metrics over time

### Challenge: Substitution Gaps

**Symptom:** Substitutes struggle to deliver
**Solution:**
- Strengthen speaker notes
- Create module-specific handoff docs
- Record successful deliveries as reference

---

## Metrics to Track

### Quality Metrics

| Metric | Target | Source |
|--------|--------|--------|
| Student satisfaction scores | >4.2/5.0 | Post-session surveys |
| Content accuracy | <2 corrections per module | Student feedback, QA |
| Timing accuracy | Within 5% of planned | Session recordings |

### Process Metrics

| Metric | Target | Source |
|--------|--------|--------|
| Briefs locked before production | 100% | Git history |
| Speaker notes complete | 100% of sessions | Content audit |
| Peer reviews before delivery | >80% of new content | PR history |

### Scaling Metrics

| Metric | Target | Source |
|--------|--------|--------|
| Successful substitutions | >90% no quality issues | Substitute feedback |
| New instructor ramp time | <3 weeks to first delivery | Onboarding tracking |
| Cross-instructor consistency | Student can't identify instructor change | Student surveys |

---

## See Also

- [[Quality-Assurance]] — Quality gates and checklists
- [[Four-Phase-Workflow]] — The complete methodology
- [[Speaker-Notes-Best-Practices]] — Writing effective notes
