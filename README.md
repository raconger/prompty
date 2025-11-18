# Prompty 🎯

> Get to great work with Claude faster - Context templates and best practices for AI-assisted development

Prompty is a framework for effective context management when working with Claude and Claude Code. It compiles proven best practices from Every.to, Lenny Rachitsky, management consulting, and B2B solution design to help you get productive immediately.

## Why Prompty?

Every Claude session starts fresh. Without proper context, you spend time explaining background, preferences, and constraints - over and over. Prompty solves this with:

- ✅ **Structured templates** for common scenarios
- ✅ **Reusable context files** that persist across sessions
- ✅ **Proven patterns** from teams shipping with Claude
- ✅ **Progressive frameworks** that scale from simple to complex
- ✅ **Role-specific guidance** for PMs, developers, consultants, and more

## Quick Start

### 1. Set Up Your Project Context

Copy the template to your project root:

```bash
cp CLAUDE.md your-project/CLAUDE.md
```

Fill in the project-specific sections:
- Project overview and business context
- Tech stack and architecture
- Code standards and conventions
- Common patterns and solutions

**Why**: Claude automatically reads CLAUDE.md, giving every session consistent context.

### 2. Start Sessions with Structure

When beginning a new Claude session, use a pattern from `SESSION_START_TEMPLATE.md`:

**For Feature Development:**
```
I need to build [FEATURE] for [USER/STAKEHOLDER].

BUSINESS VALUE:
- Problem it solves: [User pain point]
- Expected impact: [Metrics/outcomes]

TECHNICAL SCOPE:
- Components affected: [List]
- Integration points: [APIs, databases]

SUCCESS CRITERIA:
[ ] [Specific outcome 1]
[ ] [Specific outcome 2]
```

**For Debugging:**
```
I'm investigating [PROBLEM] affecting [USERS].

SYMPTOMS:
- What's happening: [Observable behavior]
- When it started: [Timeline]
- Impact: [Severity]

WHAT I'VE TRIED:
1. [Approach] - Result: [What happened]

HYPOTHESES:
1. [Possible cause] - Likelihood: [High/Med/Low]
```

**Why**: Structured context leads to better, faster solutions.

### 3. Reference Best Practices

When you need guidance, check `BEST_PRACTICES.md`:

- 📖 **Core Principles**: Plan before execute, first principles thinking, function over form
- 🧠 **Context Management**: CLAUDE.md pattern, progressive loading, voice dictation
- ⚡ **Workflow Patterns**: TDD, subagents, decision trees, iterative refinement
- 🤝 **Collaboration**: Codifying feedback, building AI copilots
- ✅ **Quality**: Testing strategies, security-first mindset
- ❌ **Anti-Patterns**: What to avoid and why
- 🚀 **Advanced Techniques**: Parallel workstreams, exploratory spikes

## Core Concepts

### The CLAUDE.md Pattern

Your project's instruction manual for Claude:

```
your-project/
├── CLAUDE.md          ← Claude reads this automatically
├── src/
├── tests/
└── docs/
```

**What goes in CLAUDE.md:**
- Extracted lessons from previous sessions
- Code standards and naming conventions
- Architecture patterns to follow (and avoid)
- Business context and constraints
- Success criteria for changes

**Benefit**: Consistency across all sessions, no repeated explanations.

### Progressive Context Loading

Don't dump everything upfront:

```
Level 1: Minimal → State the immediate task
         ↓
      Claude asks questions
         ↓
Level 2: Medium → Add specific details
         ↓
      Complexity emerges
         ↓
Level 3: Full → Complete context with constraints
```

**Benefit**: Right-sized context, faster responses, lower token usage.

### Codified Feedback Loop

Turn one-time feedback into permanent improvement:

```
1. Claude produces output
2. You provide feedback
3. Document pattern in CLAUDE.md
4. Future sessions follow it automatically
5. No repeated corrections
```

**Benefit**: Claude gets smarter about your project over time.

## Files in This Repository

| File | Purpose | When to Use |
|------|---------|-------------|
| `CLAUDE.md` | Template for project-specific context | Copy to your project root |
| `SESSION_START_TEMPLATE.md` | Patterns for starting sessions | Reference when beginning work |
| `BEST_PRACTICES.md` | Comprehensive guide | When you need guidance or want to level up |
| `EXAMPLE_PROMPTY_CONTEXT.md` | Filled example | See how to apply the template |
| `README.md` | This file | Getting started |

## Common Use Cases

### For Developers
- **Feature development**: TDD workflow with clear requirements
- **Debugging**: Structured problem investigation
- **Code review**: Automated quality checks
- **Refactoring**: Safe, tested improvements

### For Product Managers
- **Requirements gathering**: Structured stakeholder input
- **User story creation**: Generate from customer feedback
- **Prioritization**: Decision trees for feature ranking
- **Documentation**: PRDs and specs

### For Solution Consultants
- **Solution design**: Client-specific customization
- **Requirements analysis**: Stakeholder alignment
- **Change management**: Adoption planning
- **Proposal creation**: Structured solution documentation

### For Engineering Managers
- **Knowledge management**: Team standards and practices
- **Onboarding**: New team member resources
- **Process documentation**: Workflow and procedures
- **Architecture decisions**: ADRs and design docs

## Best Practices at a Glance

### DO ✅
- Start with clear, specific objectives
- Provide concrete examples over abstractions
- State assumptions explicitly
- Define success criteria upfront
- Update CLAUDE.md with learnings
- Use structured templates for common tasks

### DON'T ❌
- Dump entire codebases without guidance
- Leave success criteria vague
- Skip constraints and limitations
- Assume Claude remembers previous sessions
- Mix multiple unrelated tasks
- Forget business context for technical decisions

## Advanced Patterns

### Test-Driven Development Flow
1. Write the test (what should happen)
2. Run test (it fails)
3. Write minimal code to pass
4. Run test (it passes)
5. Refactor
6. Repeat

Tell Claude: "Follow TDD approach" and it will code-test-fix in a loop.

### Subagent Specialization
Spin up specialized agents for specific roles:
- Code reviewer
- Test writer
- Documentation maintainer
- Performance analyzer
- Security auditor

Each maintains its own context and memory.

### Decision Trees
For complex choices, ask Claude to:
1. Map out all options
2. List pros/cons for each
3. Assess probability of success
4. Weight against your criteria
5. Recommend with rationale

### Voice Dictation Method
Fastest way to provide rich context:
1. Use dictation to ramble about the problem
2. Include customers, stakeholders, constraints, vision
3. Let Claude structure your thoughts
4. Refine and proceed

## Real-World Examples

### Example 1: Adding Authentication

**Poor approach:**
```
Add authentication to the app
```

**Better approach:**
```
I need to add JWT authentication to our Node.js/Express API.

CURRENT STATE:
- PostgreSQL users table with bcrypt passwords
- Express API on /api/* routes
- React SPA frontend

REQUIREMENTS:
- POST /api/auth/signup - create account
- POST /api/auth/login - authenticate
- Middleware for protected routes
- JWT expiry: 7 days

CONSTRAINTS:
- Keep backwards compatibility
- No third-party auth services
- Must work with existing CORS

SUCCESS:
[ ] Users can sign up and log in
[ ] Protected routes return 401 without valid token
[ ] All tests pass
[ ] No security vulnerabilities
```

**Result**: Claude has everything needed to implement correctly first time.

### Example 2: Investigating Performance Issue

**Poor approach:**
```
The app is slow, fix it
```

**Better approach:**
```
Investigating slow API response times affecting dashboard users.

SYMPTOMS:
- What: Dashboard loads taking 8-10 seconds (normally 2s)
- When: Started yesterday after deployment
- Impact: 500+ daily active users affected

WHAT I'VE TRIED:
1. Checked server resources - CPU/memory normal
2. Reviewed recent code changes - found new N+1 query
3. Ran EXPLAIN on slow query - missing index

HYPOTHESIS:
New feature added query without proper indexing.
Likelihood: High (EXPLAIN shows sequential scan)

INVESTIGATION PLAN:
1. Profile database queries during dashboard load
2. Identify specific slow queries
3. Add appropriate indexes
4. Test with production-scale data
5. Verify response times return to <2s

SUCCESS = Dashboard loads in <2s for 95th percentile
```

**Result**: Focused investigation with clear target.

## Measurement & Improvement

Track what matters:

**Productivity:**
- Time from idea to working code
- Bugs caught before deployment
- Test coverage percentage

**Quality:**
- Production bugs per release
- Performance benchmarks
- Security scan results

**Collaboration:**
- Knowledge captured in CLAUDE.md
- Onboarding time reduction
- Team feedback

**Continuous improvement:**
- Weekly: Update CLAUDE.md with learnings
- Monthly: Analyze interaction patterns
- Quarterly: Assess impact on delivery

## Contributing

Prompty improves through community input:

- 💡 **Share patterns** that work for your team
- 📝 **Contribute examples** for different roles/scenarios
- 🐛 **Report issues** with templates or practices
- ⭐ **Star the repo** if you find it useful

## Resources

### From Every.to
- [How I Use Claude Code to Ship Like a Team of Five](https://every.to/source-code/how-i-use-claude-code-to-ship-like-a-team-of-five)
- [Claude Code Camp series](https://every.to/source-code/claude-code-camp)

### From Lenny Rachitsky
- [Everyone Should Be Using Claude Code More](https://www.lennysnewsletter.com/p/everyone-should-be-using-claude-code)
- [Build Your Personal AI Copilot](https://www.lennysnewsletter.com/p/build-your-personal-ai-copilot)

### From Anthropic
- [Claude Documentation](https://docs.claude.com/)
- [Prompt Engineering Guide](https://docs.anthropic.com/claude/docs/prompt-engineering)

## FAQ

**Q: Do I need to fill out every section of CLAUDE.md?**
A: No. Start minimal and add sections as they become relevant.

**Q: Can I modify the templates for my needs?**
A: Absolutely! These are starting points. Adapt to your context.

**Q: How often should I update CLAUDE.md?**
A: Whenever you give Claude feedback or learn a new pattern. Weekly review is good practice.

**Q: Does this work with other AI assistants?**
A: The principles apply broadly, but templates are optimized for Claude.

**Q: What if my team has different preferences?**
A: Customize templates to match your team's standards and workflows.

## License

MIT - Use freely, adapt to your needs, share improvements.

## Changelog

### 2025-11-18 - Initial Release
- Core templates: CLAUDE.md, SESSION_START_TEMPLATE.md
- Comprehensive best practices guide
- Example context for Prompty itself
- README with quick start

---

**Get started now**: Copy CLAUDE.md to your project and start your next session with structure. 🚀

Made with ❤️ for developers working smarter with Claude.
