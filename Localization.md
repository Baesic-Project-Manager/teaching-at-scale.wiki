# Localization Guide

Adapting Teaching at Scale for different languages, cultures, and educational contexts.

---

## Overview

The Teaching at Scale methodology was developed for English-language professional certificate programs. This guide covers how to adapt it for:

- Different languages
- Different educational cultures
- Different organizational contexts
- Different content domains

---

## Language Adaptation

### Templates

#### Translating Templates

When translating templates to another language:

1. **Translate section headers** but keep structure
2. **Adapt examples** to be culturally relevant
3. **Keep technical terms** where no good equivalent exists
4. **Maintain formatting** (tables, checkboxes, etc.)

Example:
```markdown
# Original
## Voice and Tone

### USE this tone:
> "Let me be honest with you..."

# Spanish Translation
## Voz y Tono

### USA este tono:
> "Les voy a ser sincero..."
```

#### Creating Parallel Versions

For bilingual environments, consider:

```
templates/
├── en/
│   ├── 02-presentation-brief.md
│   └── ...
├── es/
│   ├── 02-resumen-presentacion.md
│   └── ...
└── fr/
    ├── 02-brief-presentation.md
    └── ...
```

### Pipeline Skills

#### Transcription

Whisper supports multiple languages. Configure in `recording_config.json`:

```json
{
  "transcription": {
    "language": "es",
    "task": "transcribe"
  }
}
```

Supported languages include Spanish, French, German, Portuguese, Italian, Chinese, Japanese, Korean, and many others.

#### Skill Prompts

AI skill prompts need translation and cultural adaptation:

```python
SKILL_PROMPTS = {
    "lms-recap": {
        "en": """You are creating a student-facing recap...""",
        "es": """Estás creando un resumen para estudiantes...""",
    }
}
```

Consider:
- Appropriate formality level (tu vs usted, etc.)
- Cultural communication norms
- Local educational terminology

---

## Educational Context Adaptation

### Academic vs Professional

| Aspect | Academic | Professional |
|--------|----------|--------------|
| Tone | More formal | Conversational |
| Examples | Theoretical | Real-world |
| Assessment | Exams, papers | Practical application |
| Timing | Semester-long | Intensive/cohort-based |

#### Adapting Templates for Academic Use

**Brief template changes:**
- Add "Learning Outcomes" section mapping to accreditation standards
- Include "Assessment Alignment" section
- Extend timing for reflection activities

**Speaker notes changes:**
- More formal language
- Citations for claims
- Less colloquial humor

### K-12 vs Higher Ed vs Professional

| Aspect | K-12 | Higher Ed | Professional |
|--------|------|-----------|--------------|
| Session length | 45-50 min | 75-180 min | 60-120 min |
| Engagement | High interactivity | Discussion-based | Application-focused |
| Pacing | Faster | Variable | Moderate |
| Slide density | Low | Medium | Medium-high |

Adjust timing calculations accordingly:

```
# K-12 (45 min session)
Slide pace: 1.5-2 min/slide
Activity time: 15-20 min
Max content slides: 10-12

# Higher Ed (75 min lecture)
Slide pace: 2-2.5 min/slide
Discussion time: 10-15 min
Max content slides: 20-25

# Professional (90 min workshop)
Slide pace: 2.5-3 min/slide
Activity time: 15-20 min
Max content slides: 20-24
```

---

## Organizational Adaptation

### Corporate Training

Adaptations for corporate environments:

**Branding:**
- Replace colors in design system
- Add company logo placement guidelines
- Follow corporate style guide

**Content:**
- Link to company policies
- Use internal examples
- Reference company tools/processes

**Delivery:**
- Shorter sessions (people have meetings)
- More frequent breaks
- Mobile-friendly materials

### Government/Public Sector

**Accessibility requirements:**
- WCAG 2.1 AA compliance
- Screen reader compatibility
- Closed captions for all video

**Security considerations:**
- Data handling for recordings
- Approved AI tools only
- Network restrictions

**Procurement:**
- Document tool choices
- Justify open-source selection
- Plan for audit trails

### Nonprofit/Education

**Resource constraints:**
- Emphasize free tools
- Reduce infrastructure requirements
- Document volunteer workflows

**Scale considerations:**
- Large cohort handling
- Volunteer instructor support
- Limited tech support

---

## Domain-Specific Adaptation

### Technical Content

For programming, engineering, or technical courses:

**Additional considerations:**
- Code block formatting in slides
- Live demo integration
- Lab environment setup

**Timing adjustments:**
- Allow for debugging
- More buffer time
- Shorter slide explanations, longer activities

### Healthcare/Medical

**Compliance requirements:**
- HIPAA-compliant examples
- Patient privacy in case studies
- Credential verification

**Content validation:**
- Medical accuracy review
- Current guidelines citation
- Disclaimer requirements

### Legal/Financial

**Regulatory considerations:**
- Jurisdiction-specific content
- Compliance disclaimers
- Update frequency requirements

---

## Creating a Localization Fork

### When to Fork

Fork the methodology when you need:
- Significant structural changes
- Persistent language/cultural adaptation
- Organization-specific customization

### How to Fork

1. **Fork all three repos:**
   - teaching-at-scale
   - curriculum-dev-kit
   - recording-pipeline

2. **Create localization branch:**
   ```bash
   git checkout -b localization/es-mx
   ```

3. **Update cross-references:**
   - Change wiki links
   - Update ecosystem documentation
   - Adjust examples

4. **Maintain upstream sync:**
   - Track main repo releases
   - Merge methodology updates
   - Adapt new features

### Sharing Back

If your adaptations could benefit others:

1. Open Discussion in main repo
2. Share your adaptation approach
3. Consider creating a "localization guide" PR
4. Help others adapting for similar contexts

---

## Checklist for Localization

### Language Translation

- [ ] Templates translated
- [ ] Examples culturally appropriate
- [ ] Technical terms handled consistently
- [ ] Skill prompts adapted
- [ ] Pipeline language configured

### Educational Context

- [ ] Timing calculations adjusted
- [ ] Engagement style adapted
- [ ] Assessment alignment updated
- [ ] Delivery format accommodated

### Organizational Context

- [ ] Branding integrated
- [ ] Compliance requirements met
- [ ] Security considerations addressed
- [ ] Infrastructure constraints handled

### Testing

- [ ] Full module built using adapted materials
- [ ] Delivered to target audience
- [ ] Feedback collected
- [ ] Iterations complete

---

## Getting Help

For localization support:

1. **Search Discussions** for similar adaptations
2. **Start a Discussion** describing your context
3. **Connect with others** doing similar work
4. **Share your experience** to help future localizers

---

## See Also

- [[Contributing]] — General contribution guidelines
- [[Templates-Guide]] — Understanding template structure
- [[Case-Study]] — Real implementation examples
