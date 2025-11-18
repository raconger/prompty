# Best Practices for Working with Claude & Claude Code

Compiled from Every.to, Lenny Rachitsky, management consulting, and B2B solution design expertise.

## Table of Contents
1. [Core Principles](#core-principles)
2. [Context Management](#context-management)
3. [Workflow Patterns](#workflow-patterns)
4. [Collaboration Strategies](#collaboration-strategies)
5. [Quality & Testing](#quality--testing)
6. [Anti-Patterns to Avoid](#anti-patterns-to-avoid)
7. [Advanced Techniques](#advanced-techniques)

## Core Principles

### 1. Think "Claude Local" Not "Claude Code"
**Source**: Lenny Rachitsky

Reframe Claude Code as an intelligent local agent, not just a coding tool:
- Use it for file organization and system diagnostics
- Analyze documents, recordings, and data
- Manage your personal or project workspace
- Research and exploration tasks

**Example**: Run Claude Code from your home directory to organize downloads, find duplicates, or analyze disk usage patterns.

### 2. Plan Before Execute
**Source**: Every.to

A detailed, high-level plan prevents Claude from wandering into irrelevant territory:
- Write out the full scope before starting
- Break down into clear, sequential steps
- Define what's in scope and out of scope
- Set guardrails on what Claude shouldn't modify

**Why it matters**: Prevents costly token usage and keeps work focused.

### 3. First Principles Thinking
**Source**: Management Consulting

Question assumptions and build solutions from fundamentals:
- Disregard current solutions temporarily
- Identify core drivers and constraints
- Build up from basic principles
- Challenge inherited patterns

**Application**: When facing a complex problem, ask Claude to analyze it from first principles before jumping to solutions.

### 4. Function Over Form
**Source**: B2B Software Design

Prioritize efficiency and clarity:
- Clean, intuitive interfaces beat flashy designs
- Time efficiency is critical in business contexts
- Help users complete tasks quickly and accurately
- Measure success by outcomes, not aesthetics

## Context Management

### The CLAUDE.md Pattern
**Source**: Every.to

Create a project-specific instruction manual that persists across sessions:

**What to include:**
- Extracted lessons from previous sessions
- Code standards and conventions
- Architecture patterns and anti-patterns
- Business context and constraints
- Common problem-solution patterns

**Benefits:**
- Claude automatically references this context
- Consistent standards across sessions
- Team knowledge gets codified
- New team members onboard faster

**Usage:** Place CLAUDE.md in your project root. Claude will read it automatically.

### Context Layers Framework

Build context progressively:

```
Layer 1: IMMEDIATE TASK
├─ What I'm doing right now
├─ Why it matters
└─ What success looks like

Layer 2: PROJECT CONTEXT
├─ Project purpose and users
├─ Technical architecture
└─ Constraints and requirements

Layer 3: DOMAIN KNOWLEDGE
├─ Industry context
├─ Business rules
└─ Terminology

Layer 4: ORGANIZATIONAL CONTEXT
├─ Team structure
├─ Company priorities
└─ Historical lessons
```

**Rule of thumb**: Start with Layer 1. Add layers only when needed.

### Voice Dictation Method
**Source**: Lenny Rachitsky

Use dictation to rapidly capture context:

1. Ramble about the problem
2. Describe customers and stakeholders
3. Share background and history
4. Outline constraints and vision
5. Let Claude structure it

**Why**: Faster than writing, captures nuance, includes things you'd forget.

### Progressive Context Loading

Start minimal, expand as needed:

**Pattern:**
```
Attempt 1: Minimal context
↓
Claude asks clarifying questions
↓
Attempt 2: Add specific details
↓
Complexity emerges
↓
Attempt 3: Full context with constraints
```

**Don't front-load everything** - provide context in response to Claude's needs.

## Workflow Patterns

### 1. Test-Driven Development Flow
**Source**: Every.to

Flip the normal process - write tests first:

```
1. Write the test (what should happen)
2. Run test (it fails - good!)
3. Write minimal code to pass
4. Run test (it passes - good!)
5. Refactor if needed
6. Repeat
```

**Build into your plan**: Tell Claude to follow TDD, it will code-test-fix in a loop.

**Benefits:**
- Catches regressions immediately
- Documents expected behavior
- Gives Claude a clear target
- Builds confidence in changes

### 2. Subagent Pattern
**Source**: Every.to

Spin up specialized AI agents for specific roles:

**What are subagents:**
- Separate conversation windows
- Specialized system prompts
- Dedicated memory and notes
- Scoped tool access

**Use cases:**
- Code reviewer (checks for patterns)
- Test writer (generates test cases)
- Documentation writer (maintains docs)
- Performance analyzer (benchmarks)
- Security auditor (scans for vulnerabilities)

**Pattern:**
```
Main session: Coordination and integration
├─ Subagent 1: Feature implementation
├─ Subagent 2: Test coverage
└─ Subagent 3: Documentation updates
```

**Why**: Specialization improves output quality, parallel work speeds delivery.

### 3. Decision Tree Methodology
**Source**: Management Consulting

Use for choosing optimal solutions:

```
Decision Point
├─ Option A
│  ├─ Pros: [...]
│  ├─ Cons: [...]
│  └─ Probability of success: [...]
├─ Option B
│  ├─ Pros: [...]
│  ├─ Cons: [...]
│  └─ Probability of success: [...]
└─ Recommendation: [Based on criteria]
```

**Ask Claude to:**
- Map out decision trees for complex choices
- Weight options against your criteria
- Consider probability and risk
- Document rationale for future reference

### 4. Iterative Refinement Cycle

**Pattern:**
```
1. Ship minimal viable solution
2. Gather feedback (automated tests, user feedback, performance data)
3. Codify lessons into CLAUDE.md
4. Improve based on learnings
5. Repeat
```

**Key insight**: Each iteration makes Claude smarter for the next one.

### 5. Stakeholder Engagement Process
**Source**: Management Consulting + B2B Software

Systematic approach to gathering requirements:

```
Phase 1: DISCOVERY
├─ Map stakeholders (primary, secondary, influencers)
├─ Understand pain points
├─ Identify success criteria per stakeholder
└─ Surface constraints and priorities

Phase 2: ALIGNMENT
├─ Validate understanding with stakeholders
├─ Resolve conflicting requirements
├─ Set expectations
└─ Define decision-making process

Phase 3: DESIGN
├─ Create solution aligned to needs
├─ Document trade-offs made
├─ Build in feedback loops
└─ Plan for adoption/change management

Phase 4: VALIDATION
├─ Test with representative users
├─ Measure against success criteria
├─ Iterate based on feedback
└─ Prepare for handoff
```

**Use Claude to**: Document stakeholder conversations, map requirements, track decisions.

## Collaboration Strategies

### 1. From Individual Contributor to Team Lead
**Source**: Every.to

Claude Code enables a shift in role:

**Traditional**: You plan implementation details and write code
**With Claude**: You define outcomes, Claude handles implementation

**New responsibilities:**
- Product specification
- Outcome definition
- Quality standards
- Integration oversight
- Architecture decisions

**Skills to develop:**
- Clear outcome articulation
- Effective delegation
- Quality assessment
- System thinking

### 2. Codifying Feedback
**Source**: Every.to

Turn feedback into reusable assets:

**Pattern:**
```
1. Claude produces output
2. You provide feedback
3. Document feedback in CLAUDE.md as a standard
4. Future sessions automatically follow standard
5. No repeated corrections needed
```

**Example:**
```markdown
## Code Review Standards

### Naming Conventions
❌ Bad: `getData()`
✅ Good: `fetchUserProfileById()`

Rationale: Specific function names improve maintainability

### Error Handling
Always include context in error messages:
❌ Bad: `throw new Error("Invalid input")`
✅ Good: `throw new Error(\`Invalid user ID: ${userId}. Expected positive integer.\`)`
```

### 3. Building Personal AI Copilots
**Source**: Lenny Rachitsky

Use Project features in Claude/ChatGPT:

**Setup:**
1. Create a project for each major work area
2. Upload reference documents
3. Dictate context about your role, team, goals
4. Build custom instructions

**Maintenance:**
- Add examples of good/bad outputs
- Update with new context as projects evolve
- Include templates you use frequently

**Pro tip**: Use the smartest model available - you're not operating at scale.

## Quality & Testing

### 1. Comprehensive Testing Strategy

**Test pyramid:**
```
        /\
       /E2E\         <- Few, critical path tests
      /------\
     /Integration\   <- Moderate, key interactions
    /------------\
   /Unit Tests    \  <- Many, fast, specific
  /----------------\
```

**Tell Claude:**
- Expected test coverage percentage
- Which testing frameworks to use
- What needs integration vs unit tests
- Performance benchmarks to hit

### 2. Quality Gates

Define clear checkpoints:

```
Before committing:
[ ] All tests pass
[ ] No linter errors
[ ] Code reviewed (by Claude or human)
[ ] Performance benchmarks met
[ ] Documentation updated

Before deploying:
[ ] Integration tests pass
[ ] Security scan clean
[ ] Stakeholder approval
[ ] Rollback plan ready
```

**Use Claude to**: Run quality checks automatically, generate checklists, verify compliance.

### 3. Performance & Scalability
**Source**: B2B Software Design

Always consider scale:

**Questions to answer:**
- How many users/requests?
- What's acceptable latency?
- What's the data volume?
- What are peak load patterns?

**Ask Claude to:**
- Benchmark current performance
- Identify bottlenecks
- Propose optimization strategies
- Document performance assumptions

### 4. Security-First Mindset

Build security in from the start:

**Common vulnerabilities** (OWASP Top 10):
- Injection (SQL, command, XSS)
- Broken authentication
- Sensitive data exposure
- XML external entities
- Broken access control
- Security misconfiguration
- Cross-site scripting (XSS)
- Insecure deserialization
- Using components with known vulnerabilities
- Insufficient logging & monitoring

**Tell Claude explicitly:** "Check for and prevent OWASP Top 10 vulnerabilities"

## Anti-Patterns to Avoid

### ❌ Context Dumping
**Problem**: Pasting entire codebases without guidance
**Solution**: Provide targeted file paths and specific focus areas

### ❌ Vague Success Criteria
**Problem**: "Make it better" or "Fix the bugs"
**Solution**: Define specific, measurable outcomes

### ❌ Ignoring Constraints
**Problem**: Not specifying limitations or guardrails
**Solution**: Explicitly state what can't change, time limits, resource constraints

### ❌ Mixing Multiple Tasks
**Problem**: Asking for unrelated changes in one prompt
**Solution**: Break into separate, focused sessions or structure clearly

### ❌ Forgetting Business Context
**Problem**: Pure technical requests without business rationale
**Solution**: Always include why it matters and for whom

### ❌ No Feedback Loop
**Problem**: Claude makes same mistakes across sessions
**Solution**: Codify feedback into CLAUDE.md

### ❌ Assuming Memory
**Problem**: Referencing previous sessions as if Claude remembers
**Solution**: Each session starts fresh - provide context

### ❌ Over-Specifying Implementation
**Problem**: Dictating exact code instead of desired outcome
**Solution**: Describe what, not how (unless you have specific constraints)

## Advanced Techniques

### 1. Parallel Workstreams

Maximize throughput by running parallel sessions:

```
Session 1: Feature implementation
Session 2: Test coverage
Session 3: Documentation
Session 4: Performance optimization

Coordinate: Main session integrates all work
```

**When to use**: Large projects with independent components

### 2. Exploratory Spikes

Before full implementation, run time-boxed exploration:

```
Prompt: "Spend 30 minutes exploring [TECHNOLOGY/APPROACH].
Research and report back on:
- Viability for our use case
- Integration complexity
- Performance characteristics
- Learning curve
- Recommendation: proceed or try alternative"
```

**Benefits**: Reduces risk, informs decisions, faster than full implementation

### 3. Prototype-Driven Design
**Source**: Lenny Rachitsky

Use Claude Artifacts or similar for rapid prototyping:

**Pattern:**
1. Describe desired outcome
2. Claude generates interactive prototype
3. Iterate in real-time
4. Once validated, implement properly

**Use cases:**
- UI mockups
- Data visualizations
- Algorithm demonstrations
- Configuration examples

### 4. Structured Problem-Solving

For complex issues, use frameworks:

**5 Whys:**
```
Problem: System is slow
Why? Database queries are slow
Why? Missing indexes
Why? Schema wasn't optimized for read patterns
Why? Requirements changed after initial design
Why? No feedback loop between product and engineering
Root cause: Process gap
```

**Ask Claude to**: Guide you through structured problem-solving, document findings.

### 5. Living Documentation

Make docs that stay current:

**Pattern:**
```
1. Generate docs from code/tests
2. Add business context manually
3. Validate docs automatically (tests)
4. Update docs when code changes
5. Review docs in PR process
```

**Tools:**
- JSDoc/TypeDoc for code
- Tests as documentation
- Architecture Decision Records (ADRs)
- CLAUDE.md for conventions

### 6. Custom Slash Commands

Create reusable workflows:

**Example commands:**
```
/review-code - Run through quality checklist
/optimize - Performance analysis and recommendations
/document - Generate/update documentation
/test - Generate test cases for current feature
/security - Security audit
```

**Setup**: Define in .claude/commands/ directory

### 7. Hooks for Automation

Automate repetitive checks:

**Example hooks:**
- Pre-commit: Run linter, tests
- Post-edit: Update related docs
- Session-start: Load project context
- Pre-push: Security scan

## Measurement & Improvement

### Track What Matters

**Productivity metrics:**
- Time from idea to working code
- Bugs caught before deployment
- Test coverage percentage
- Documentation completeness
- Stakeholder satisfaction

**Quality metrics:**
- Production bugs per release
- Performance benchmarks
- Security vulnerabilities
- Code maintainability score
- Technical debt reduction

**Collaboration metrics:**
- Feedback incorporation rate
- Knowledge shared (CLAUDE.md updates)
- Onboarding time for new contributors
- Decision documentation quality

### Continuous Improvement

**Weekly:**
- Review what worked/didn't
- Update CLAUDE.md with learnings
- Refine context templates

**Monthly:**
- Analyze patterns in Claude interactions
- Identify repetitive tasks to automate
- Update best practices doc
- Share learnings with team

**Quarterly:**
- Assess impact on delivery speed
- Evaluate quality trends
- Refine workflows and standards
- Set new goals

## Role-Specific Applications

### Product Managers
- Use Claude for market research synthesis
- Generate user stories from customer conversations
- Create PRDs with Claude as thought partner
- Analyze feedback and prioritize features

### Developers
- TDD workflow for all features
- Code review automation
- Performance profiling
- Security scanning

### Solution Consultants
- Requirements gathering documentation
- Solution design with decision trees
- Client-specific customization
- Change management planning

### Technical Writers
- Documentation generation
- Example creation
- Consistency checking
- Multi-format content creation

### Engineering Managers
- Architectural decision records
- Team knowledge management
- Process documentation
- Onboarding materials

## Quick Reference

### Starting a Session
1. State clear objective
2. Provide relevant context
3. Define success criteria
4. Specify constraints

### During Work
1. Plan before executing
2. Follow TDD when coding
3. Validate assumptions
4. Document decisions

### Ending a Session
1. Codify learnings in CLAUDE.md
2. Document open questions
3. Update project docs
4. Plan next session

### When Stuck
1. Ask Claude to analyze from first principles
2. Use decision tree for choosing approaches
3. Run exploratory spike
4. Seek clarifying questions

---

## Additional Resources

### From Every.to
- Claude Code Camp series
- Weekly Claude tips
- Case studies from teams using Claude

### From Lenny Rachitsky
- "Build Your Personal AI Copilot"
- "How I AI" series
- Claude Code for non-technical users

### From Anthropic
- Claude Code documentation
- Prompting best practices
- Context window management
- Model Context Protocol (MCP)

---

**Remember**: These are guidelines, not rules. Adapt to your context, team, and needs. The best practice is the one that works for you.

**Last Updated**: 2025-11-18
