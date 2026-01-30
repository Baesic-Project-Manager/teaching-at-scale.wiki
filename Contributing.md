# Contributing to Teaching at Scale

How to contribute improvements to the methodology and tools.

---

## Ways to Contribute

### Documentation

- Fix typos or unclear explanations
- Add examples from your experience
- Improve troubleshooting guides
- Translate content (see [[Localization]])

### Templates

- Suggest template improvements
- Share adaptations for different contexts
- Report issues with template usability

### Pipeline Skills

- Propose new AI skills
- Improve existing prompts
- Share custom skills you've built

### Share Your Experience

- Post in Discussions (Show and Tell category)
- Submit case study data
- Answer community questions

---

## Contribution Process

### For Documentation/Wiki

Wiki edits can be made directly through GitHub:

1. Navigate to the wiki page you want to edit
2. Click "Edit" in the top right
3. Make your changes
4. Add a descriptive commit message
5. Submit the change

For larger changes:

1. Fork the relevant repo
2. Clone the wiki:
   ```bash
   git clone https://github.com/Baesic-Project-Manager/teaching-at-scale.wiki.git
   ```
3. Make changes locally
4. Push to your fork
5. Open an issue describing the changes

### For Code/Templates

1. **Open an Issue first** describing the change
2. Wait for feedback on approach
3. Fork the repository
4. Create a descriptive branch:
   ```bash
   git checkout -b improve-brief-template
   ```
5. Make changes
6. Test your changes
7. Submit a Pull Request

### For New Skills

1. Start a Discussion in the recording-pipeline repo
2. Share your prompt draft
3. Include sample inputs and expected outputs
4. Collaborate on refinement
5. Once validated, submit as PR

---

## What Makes a Good Contribution

### Documentation

**Good:**
- Fixes a specific problem or gap
- Includes examples
- Follows existing style
- Links to related pages

**Less helpful:**
- Rewrites for style preference only
- Adds complexity without value
- Contradicts established methodology

### Templates

**Good:**
- Addresses a real workflow problem
- Maintains backward compatibility
- Includes migration guidance
- Tested on actual modules

**Less helpful:**
- Adds sections "just in case"
- Breaks existing workflows
- Theoretical improvements without testing

### Code

**Good:**
- Follows existing patterns
- Includes documentation
- Adds or updates tests
- Handles edge cases

**Less helpful:**
- Major refactors without discussion
- Style-only changes
- Missing error handling

---

## Style Guidelines

### Wiki Pages

**Formatting:**
- Use sentence case for headings ("Getting started" not "Getting Started")
- Include "See Also" section with 3-5 related pages
- Add to sidebar if creating new page
- Test all links before submitting

**Content:**
- Be concise — every sentence should add value
- Use examples to illustrate concepts
- Prefer tables for comparisons
- Include code blocks for commands/configs

**Structure:**
```markdown
# Page Title

One-sentence description of what this page covers.

---

## First Section

Content here...

---

## See Also

- [[Related-Page-1]] — Brief description
- [[Related-Page-2]] — Brief description
```

### Code

**Python:**
- Follow PEP 8 style guidelines
- Include docstrings for functions
- Type hints for function signatures
- Meaningful variable names

**Templates:**
- Include version header
- Document all placeholders
- Provide examples for complex sections

### Prompts (AI Skills)

- Include clear input/output specifications
- Document required context variables
- Test with multiple real transcripts
- Note known limitations

---

## Testing Your Changes

### Documentation

1. Preview markdown locally or in GitHub
2. Click all links to verify they work
3. Check formatting renders correctly
4. Read through as if new to the project

### Templates

1. Use the template on a real module
2. Verify all sections make sense
3. Time how long completion takes
4. Get feedback from another user if possible

### Code

```bash
# Run existing tests
python -m pytest

# Run the script you modified
python scripts/your_script.py test_input

# Check types
python -m mypy scripts/
```

### Skills

1. Run against 3+ different transcripts
2. Check output quality
3. Verify edge cases (short videos, multiple speakers)
4. Document any failure modes

---

## Code of Conduct

### Be Respectful

- Assume good intent
- Constructive criticism only
- Acknowledge others' contributions

### Be Helpful

- Answer questions when you can
- Share your experience
- Point to relevant documentation

### Be Patient

- Maintainers have limited time
- Complex changes take time to review
- Not every suggestion will be accepted

---

## Getting Help

### Before Contributing

- Read existing documentation
- Search issues and discussions
- Check if someone else is working on it

### During Contribution

- Ask questions in the issue/PR
- Tag maintainers if stuck
- Be responsive to feedback

### After Contributing

- Help review others' contributions
- Update documentation as needed
- Stay engaged with the community

---

## Recognition

Contributors are recognized through:

- GitHub contributor graphs
- Acknowledgment in release notes
- Case studies featuring your improvements
- Invitation to provide feedback on major changes

---

## Maintainer Notes

For those maintaining the repositories:

### Reviewing PRs

1. Check for breaking changes
2. Verify tests pass
3. Review documentation updates
4. Test manually if significant change

### Releasing Updates

1. Update version numbers
2. Update Template-Changelog
3. Announce in Discussions
4. Update wiki cross-references

---

## See Also

- [[Getting-Started]] — New to the methodology
- [[Template-Changelog]] — What's changed in templates
- [[Localization]] — Adapting for different contexts
- [[FAQ]] — Common questions
