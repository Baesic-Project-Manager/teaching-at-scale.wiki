# Content Lifecycle

Managing curriculum through creation, updates, deprecation, and archiving.

---

## Overview

Curriculum content has a lifecycle:

```mermaid
flowchart LR
    A[Create] --> B[Maintain]
    B --> C[Update]
    C --> B
    B --> D[Deprecate]
    D --> E[Archive]
```

This guide covers strategies for each phase.

---

## Content States

| State | Description | Visibility | Editable |
|-------|-------------|------------|----------|
| **Draft** | In development | Team only | Yes |
| **Active** | Current version | Students | Minor edits |
| **Updating** | Major revision in progress | Students (old version) | New version |
| **Deprecated** | Being phased out | Limited | No |
| **Archived** | Historical reference | Team only | No |

---

## When to Update vs Create New

### Update Existing Content When:

- Fixing errors or outdated information
- Minor structural improvements
- Adding clarifying examples
- Updating statistics or references

**Process:**
1. Create update branch
2. Make changes
3. Review and merge
4. Increment patch version (e.g., 2.0.0 → 2.0.1)

### Create New Version When:

- Significant pedagogical changes
- Major structural reorganization
- New learning objectives
- Technology platform changes

**Process:**
1. Archive current version
2. Create from new brief
3. Follow full four-phase workflow
4. Increment major version (e.g., 2.0 → 3.0)

### Decision Matrix

| Change Type | Scope | Action |
|-------------|-------|--------|
| Typo fix | One slide | Update in place |
| Updated statistic | Few slides | Patch update |
| New example | One section | Minor update |
| Reorganized section | Multiple slides | Create branch, review |
| New case study | Core content | New brief required |
| Different framework | Entire module | New version |

---

## Versioning Strategy

### Version Numbers

Use semantic versioning for modules:

```
MAJOR.MINOR.PATCH

Examples:
1.0.0 - Initial release
1.0.1 - Typo fixes
1.1.0 - Added new example, clarified section
2.0.0 - Major restructure, new case study
```

### Version in File Names

```
Module_1_Risk_Management/
├── v2.0/
│   ├── 02_Brief.md
│   ├── 03_Speaker_Notes.md
│   └── Risk_Management_v2.html
└── v1.0_archive/
    ├── 02_Brief.md
    └── Risk_Management_v1.html
```

### Version Tracking

Add version info to brief header:

```markdown
<!--
Module: Risk Management
Version: 2.0.0
Created: 2024-06-15
Last Updated: 2025-01-29
Previous Version: 1.1.0
Changelog: See below
-->

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | 2025-01-29 | Major restructure, new ROAM case study |
| 1.1.0 | 2024-10-15 | Added risk register template walkthrough |
| 1.0.0 | 2024-06-15 | Initial release |
```

---

## Deprecation Process

### When to Deprecate

- Content no longer aligns with program objectives
- Technology or tools have changed significantly
- Better replacement available
- Compliance/accuracy concerns

### Deprecation Steps

1. **Announce deprecation** (minimum 1 cohort notice)
   ```
   Note: This module will be replaced in [Next Cohort].
   Updated version coming with [brief description of changes].
   ```

2. **Create replacement** (if applicable)
   - Follow full development workflow
   - Reference deprecated version for context
   - Ensure no gaps in coverage

3. **Mark as deprecated**
   - Update module status in tracking
   - Add deprecation notice to materials
   - Stop scheduling for new cohorts

4. **Transition period**
   - Both versions available temporarily
   - Direct new cohorts to new version
   - Support questions on old version

5. **Archive**
   - Move to archive location
   - Update cross-references
   - Remove from active navigation

### Deprecation Notice Template

```markdown
## Deprecation Notice

**Status:** DEPRECATED as of [Date]
**Replaced by:** [Link to new version]
**Archive date:** [Date]

### Why deprecated:
[Brief explanation]

### Migration notes:
[Key differences, what to reference in new version]
```

---

## Archive Strategy

### What to Archive

| Always Archive | Archive If Needed | Don't Archive |
|----------------|-------------------|---------------|
| Final slide deck | Draft versions | Working files |
| Speaker notes | Intermediate briefs | Personal notes |
| Brief (locked) | Research docs | Duplicate copies |
| Recordings | Prompt iterations | |
| Transcripts | | |

### Archive Structure

```
archive/
├── 2024/
│   └── Risk_Management_v1/
│       ├── README.md          # What's here, why archived
│       ├── brief.md
│       ├── slides.html
│       ├── speaker_notes.md
│       └── recordings/
│           └── cohort_jan_2024.mp4
└── 2025/
    └── Project_Planning_v2/
        └── ...
```

### Archive README Template

```markdown
# Archived Module: [Name] v[Version]

**Archived:** [Date]
**Reason:** [Why archived]
**Replaced by:** [Link or "Not replaced"]

## Contents
- brief.md - Locked presentation brief
- slides.html - Final slide deck
- speaker_notes.md - Delivery script
- recordings/ - Session recordings

## Notes
[Any important context for future reference]

## Do Not Use For
- Active instruction (outdated)
- [Other warnings]
```

### Storage Considerations

**For recordings:**
- Large files → cloud storage (S3, Google Cloud, etc.)
- Link from archive README
- Consider compression for long-term storage

**For documents:**
- Git repository works well
- Include in version control
- Consider separate archive repo for large programs

---

## Cohort-Specific Content

### Managing Cohort Variations

When content differs by cohort:

```
Module_1/
├── core/                    # Shared across cohorts
│   ├── brief.md
│   └── slides_base.html
└── cohorts/
    ├── jan_2025/
    │   ├── announcements.md
    │   └── cohort_specific.md
    └── mar_2025/
        └── ...
```

### Cohort Lifecycle

```mermaid
flowchart TD
    A[Pre-Cohort] -->|Customize content| B[Active Cohort]
    B -->|Delivery complete| C[Post-Cohort]
    C -->|Collect feedback| D[Archive or Update]
```

**Pre-Cohort:**
- Clone base content
- Customize dates, examples
- Update announcements

**Active Cohort:**
- Deliver content
- Track issues and feedback
- Minor fixes only

**Post-Cohort:**
- Collect all feedback
- Archive cohort-specific files
- Plan updates for next cohort

---

## Change Management

### Change Request Process

For significant changes:

1. **Document the request**
   ```markdown
   ## Change Request: [Brief description]

   **Requested by:** [Name]
   **Date:** [Date]
   **Module:** [Module name]

   ### Current State
   [What exists now]

   ### Proposed Change
   [What should change]

   ### Justification
   [Why this change is needed]

   ### Impact
   - [ ] Slide changes: [count]
   - [ ] Speaker note changes: [Y/N]
   - [ ] Recording impact: [Y/N]
   - [ ] Other materials: [list]
   ```

2. **Review and approve**
3. **Schedule implementation**
4. **Implement and test**
5. **Update version and changelog**

### Emergency Fixes

For urgent corrections (factual errors, broken links):

1. Fix immediately in active materials
2. Document the change
3. Update version (patch increment)
4. Notify affected instructors

---

## Audit Trail

### What to Track

| Event | Information to Record |
|-------|----------------------|
| Creation | Date, author, version |
| Update | Date, author, changes, version |
| Delivery | Date, cohort, instructor |
| Feedback | Date, source, content |
| Deprecation | Date, reason, replacement |
| Archive | Date, location, contents |

### Tracking Methods

**Git history:**
- Natural audit trail for text files
- Use meaningful commit messages
- Tag versions

**Tracking spreadsheet:**
```
| Module | Version | Status | Last Updated | Notes |
|--------|---------|--------|--------------|-------|
| Risk Mgmt | 2.0.0 | Active | 2025-01-29 | New case study |
| Planning | 1.1.0 | Updating | 2025-01-15 | v2.0 in progress |
```

**Changelog file:**
- CHANGELOG.md in each module folder
- Document all significant changes

---

## Best Practices

### Do:

- Archive before major changes
- Document why changes are made
- Keep deprecated content accessible during transition
- Use consistent versioning
- Plan updates between cohorts

### Don't:

- Delete content without archiving
- Make major changes mid-cohort
- Skip version numbers
- Forget to update cross-references
- Archive without documentation

---

## See Also

- [[Template-Changelog]] — Template version history
- [[Template-Migration]] — Upgrading templates
- [[Four-Phase-Workflow]] — Creating new content
- [[Contributing]] — Contributing improvements
