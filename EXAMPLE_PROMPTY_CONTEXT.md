# Example: Prompty Project Context

This is an example of how to fill out the CLAUDE.md template for a prompt engineering and context management project.

---

# Project Context for Claude

## Project Overview
**Prompty** is a context management framework and best practices library for working effectively with Claude and Claude Code. It helps individuals and teams get to productive work faster by providing structured templates and proven patterns.

**Business Context:**
- Primary users/stakeholders: Software engineers, product managers, solution consultants, and teams using Claude/Claude Code
- Key business outcomes: Faster time-to-productivity, higher quality AI interactions, reusable knowledge capture
- Industry/domain: AI-assisted software development, prompt engineering, developer tools

## Working Principles

### Development Philosophy
- **Clarity Over Cleverness**: Templates should be immediately understandable
- **Progressive Disclosure**: Start simple, add complexity as needed
- **Real-World Tested**: Include practices proven to work, not just theory
- **Cross-Functional**: Serve both technical and non-technical users

### Documentation Standards
**Structure:**
- Every template has a clear purpose statement
- Examples included for each pattern
- "Why" explained, not just "what" or "how"
- Quick reference sections for common tasks

**Maintenance:**
- Update when new patterns emerge from team usage
- Add real examples from actual sessions
- Remove patterns that don't work in practice
- Keep aligned with latest Claude capabilities

## Project Structure

```
/prompty
├── CLAUDE.md                      - Template for project-specific context
├── SESSION_START_TEMPLATE.md      - Patterns for starting sessions effectively
├── BEST_PRACTICES.md              - Comprehensive guide compiled from research
├── EXAMPLE_PROMPTY_CONTEXT.md     - This file - example of filled template
├── README.md                      - Getting started guide
└── examples/                      - (Future) Role-specific examples
    ├── product-manager-workflow.md
    ├── developer-tdd-flow.md
    └── solution-consultant-design.md
```

## Technical Context

### Tech Stack
- **Format**: Markdown for maximum compatibility
- **Version Control**: Git for tracking template evolution
- **Distribution**: GitHub for sharing and collaboration

### Development Workflow
1. Research best practices from trusted sources (Every.to, Lenny R, consulting firms)
2. Test patterns in real Claude/Claude Code sessions
3. Document what works, iterate on what doesn't
4. Gather community feedback
5. Refine and update templates

## Stakeholder Context

### Decision-Making Framework
- **Content Decisions**: Based on research and real-world validation
- **Structure Decisions**: Prioritize usability and accessibility
- **Trade-offs**: Comprehensiveness vs. simplicity → Start simple, layer complexity

### Communication Preferences
- **Documentation**: In-repo markdown files
- **Updates**: Through git commits with clear messages
- **Feedback Loop**: GitHub issues, pull requests, community contributions

## Domain Knowledge

### Prompt Engineering Principles
- Specificity increases quality
- Context enables better decisions
- Structure reduces ambiguity
- Examples clarify expectations
- Constraints prevent drift

### Common Workflows
1. **Starting New Project**: Copy CLAUDE.md template, fill project specifics
2. **Beginning Session**: Use SESSION_START_TEMPLATE.md for context
3. **Learning Best Practices**: Reference BEST_PRACTICES.md
4. **Encountering Issues**: Check anti-patterns section
5. **Improving Over Time**: Update CLAUDE.md with learnings

### Known Issues & Technical Debt
- Templates are opinionated - users should adapt to their context
- Examples are needed for more roles and use cases
- Would benefit from video walkthroughs
- Need to keep updated as Claude capabilities evolve

## Success Criteria

### For Templates
- [ ] Clear purpose and use case
- [ ] Concrete examples included
- [ ] Easy to customize
- [ ] Tested in real sessions
- [ ] Positive user feedback

### For Best Practices
- [ ] Sourced from credible references
- [ ] Validated through usage
- [ ] Clearly explained with rationale
- [ ] Actionable (not just theoretical)
- [ ] Regularly updated

## Common Patterns & Solutions

### Problem: Too Much Context Overwhelms Sessions
**Context:** Users dump entire documents/codebases without structure
**Solution:** Use progressive context loading pattern
**Why:** Claude works better with targeted, structured information
**How:**
1. Start with minimal context
2. Wait for Claude to ask clarifying questions
3. Add specific details in response
4. Layer in complexity only when needed

### Problem: Inconsistent Quality Across Sessions
**Context:** Each session starts from scratch, previous learnings forgotten
**Solution:** Maintain CLAUDE.md file with codified feedback
**Why:** Persistent context creates consistency
**How:**
1. When Claude does something right, document the pattern
2. When you give feedback, add it as a standard
3. Place CLAUDE.md in project root
4. Claude reads it automatically in future sessions

### Problem: Unclear Success Criteria Leads to Wrong Solutions
**Context:** Vague requests like "make it better" or "fix issues"
**Solution:** Define specific, measurable outcomes upfront
**Why:** Clear targets enable accurate solutions
**How:**
```
Instead of: "Improve performance"
Use: "Reduce API response time from 500ms to <200ms for 95th percentile"

Instead of: "Make the code better"
Use: "Refactor UserService to: 1) Extract business logic from controller,
2) Add unit tests for edge cases, 3) Reduce cyclomatic complexity to <10"
```

## Context Management

### What to Include in Sessions
When working on Prompty updates:
- Specific template or section being updated
- Research sources being incorporated
- Target user persona for the update
- Success criteria for the change
- Related files that might need updates

### What to Exclude
- Unrelated prompt engineering discussions
- Tool-specific details (those belong in separate docs)
- Implementation details of Claude itself
- Speculative future features

## Reference Materials
- Every.to Source Code series: https://every.to/source-code
- Lenny's Newsletter on AI: https://www.lennysnewsletter.com/
- Claude documentation: https://docs.claude.com/
- Prompt engineering guide: https://docs.anthropic.com/claude/docs/prompt-engineering

## Real Session Examples

### Good Context Example
```
I'm updating the SESSION_START_TEMPLATE.md to add a pattern for
debugging sessions. This should help developers quickly provide
context when investigating bugs.

TARGET USERS: Software engineers debugging issues

PATTERN TO ADD:
- Symptom description
- Impact assessment
- What's been tried
- Hypotheses ranked by likelihood
- Relevant logs/errors

SUCCESS: Developer can copy, fill in 5 fields, and get productive help

FILE: SESSION_START_TEMPLATE.md, around line 80 in the "Expanded
Context Patterns" section, after the feature development pattern.
```

**Why this works:**
- Clear objective
- Specific location
- Target user identified
- Success criteria defined
- Context provided

### Poor Context Example
```
Add more stuff to the templates
```

**Why this doesn't work:**
- No specifics on what to add
- No target file or location
- No success criteria
- No context on why

---

## How This Example Helps

This filled-in template demonstrates:
1. How to adapt the generic template to a specific project
2. What level of detail is useful
3. How to document patterns and solutions
4. How to structure context for Claude

**Use this as a reference** when creating CLAUDE.md files for your own projects.

**Remember**: Your context file should evolve as you learn. This is a living document, not a one-time setup.

---

**Last Updated**: 2025-11-18
**Maintained By**: Prompty maintainers
