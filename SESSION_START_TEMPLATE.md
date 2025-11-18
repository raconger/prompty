# Session Start Context Template

Use this template when starting a new Claude or Claude Code session to get productive immediately.

## Quick Start Template

```
I'm working on [PROJECT NAME]. Here's what you need to know:

OBJECTIVE: [What I want to accomplish in this session]

CONTEXT:
- Current state: [Where things stand now]
- End goal: [What success looks like]
- Constraints: [Time, resources, dependencies, technical limitations]

BACKGROUND:
[2-3 sentences about the project, technology, and why this work matters]

STAKEHOLDERS:
- Primary: [Who cares most about this?]
- Impact: [Who else is affected?]

APPROACH PREFERENCE:
[e.g., "Plan before executing", "TDD approach", "Iterative with checkpoints"]

FILES/AREAS IN SCOPE:
[List specific directories or files relevant to this work]

SUCCESS CRITERIA:
[ ] [Specific, measurable outcome 1]
[ ] [Specific, measurable outcome 2]
[ ] [Specific, measurable outcome 3]
```

## Expanded Context Patterns

### For Feature Development

```
I need to build [FEATURE] for [USER/STAKEHOLDER].

BUSINESS VALUE:
- Problem it solves: [User pain point]
- Expected impact: [Metrics/outcomes]
- Priority level: [High/Medium/Low and why]

TECHNICAL SCOPE:
- Components affected: [List systems/modules]
- Integration points: [APIs, databases, services]
- Performance requirements: [Speed, scale, reliability targets]

DESIGN DECISIONS NEEDED:
1. [Key architectural choice 1] - options: [A, B, C]
2. [Key implementation choice 2] - options: [A, B, C]

TESTING STRATEGY:
- Unit tests: [Coverage expectations]
- Integration tests: [What needs testing?]
- User testing: [How will we validate?]

ASSUMPTIONS:
[List what I'm assuming to be true - validate these first]

OPEN QUESTIONS:
[What I'm unsure about and need to explore]
```

### For Debugging/Investigation

```
I'm investigating [PROBLEM] that's affecting [USERS/SYSTEMS].

SYMPTOMS:
- What's happening: [Observable behavior]
- When it started: [Timeline]
- Frequency: [Always, intermittent, specific conditions]
- Impact: [Who/what is affected and how severely]

WHAT I'VE TRIED:
1. [Approach 1] - Result: [What happened]
2. [Approach 2] - Result: [What happened]

HYPOTHESES:
1. [Possible cause 1] - Likelihood: [High/Med/Low]
2. [Possible cause 2] - Likelihood: [High/Med/Low]

RELEVANT CONTEXT:
- Recent changes: [What changed before this appeared?]
- Environment: [Prod, staging, local?]
- Logs/errors: [Key error messages]

INVESTIGATION PLAN:
[If you have one, or ask Claude to develop one]

SUCCESS = [Clear definition of problem solved]
```

### For Refactoring/Optimization

```
I want to improve [COMPONENT/SYSTEM] to [DESIRED OUTCOME].

CURRENT PROBLEMS:
1. [Issue 1] - Severity: [High/Med/Low]
2. [Issue 2] - Severity: [High/Med/Low]

CONSTRAINTS:
- Must maintain: [Existing behavior/APIs]
- Cannot break: [Dependencies]
- Time available: [Timeline]
- Risk tolerance: [How aggressive can we be?]

DESIRED STATE:
[Describe what "better" looks like with specific metrics]

APPROACH:
[ ] Incremental changes with tests passing at each step
[ ] Big refactor with comprehensive testing after
[ ] Exploratory spike first, then implementation

MEASUREMENT:
How we'll know it's better:
- [Metric 1]: Current [X], Target [Y]
- [Metric 2]: Current [X], Target [Y]
```

### For Learning/Research

```
I'm trying to understand [TOPIC/SYSTEM] so I can [PURPOSE].

WHAT I KNOW:
[Current understanding - helps Claude calibrate explanations]

WHAT I NEED TO LEARN:
1. [Specific question 1]
2. [Specific question 2]
3. [Specific question 3]

WHY I NEED THIS:
[Context for why this matters - helps prioritize what's important]

LEARNING STYLE PREFERENCE:
[ ] High-level overview first, then details
[ ] Concrete examples first, then principles
[ ] Step-by-step walkthrough
[ ] Conceptual framework first

OUTPUT NEEDED:
[e.g., "Mental model I can use", "Reference doc for later",
 "Decision on which approach to take"]
```

## Context Layers Framework

### Layer 1: Immediate Task (Always Include)
- What I'm doing right now
- Why it matters
- What success looks like

### Layer 2: Project Context (Include for non-trivial tasks)
- Project purpose and users
- Technical architecture overview
- Key constraints and requirements
- See CLAUDE.md file if available

### Layer 3: Domain Knowledge (Include when relevant)
- Industry/business context
- Domain-specific terminology
- Regulatory or compliance considerations
- Market/competitive context

### Layer 4: Organizational Context (Include for strategic work)
- Team structure and decision-makers
- Company priorities and strategy
- Cultural norms and values
- Historical context (past attempts, lessons learned)

## Best Practices for Context Management

### DO:
✅ Start with a clear, specific objective
✅ Provide concrete examples over abstract descriptions
✅ State your assumptions explicitly
✅ Define success criteria upfront
✅ Use bullet points and clear structure
✅ Reference specific file paths when relevant
✅ Include relevant error messages or logs
✅ State your preferred working style
✅ Update context as you learn more

### DON'T:
❌ Dump entire codebases without guidance
❌ Assume Claude remembers previous sessions
❌ Leave success criteria vague
❌ Skip constraints and limitations
❌ Mix multiple unrelated tasks without structure
❌ Forget to specify what should NOT be changed
❌ Omit business context for technical decisions

## Voice Dictation Pattern (Lenny Rachitsky Method)

For complex context, use voice dictation to "ramble" about:

1. **The Problem**: What's not working or what's needed?
2. **The Customer/User**: Who's affected and how?
3. **Background**: How did we get here?
4. **Stakeholders**: Who cares and why?
5. **Constraints**: What limits our options?
6. **Vision**: What's the ideal outcome?

Claude can structure your rambling into organized context.

## Progressive Context Loading

Start minimal, add context as needed:

**Initial Prompt** (Minimal):
```
I need to add user authentication to the app. Should use JWT tokens.
```

**If Claude Needs More** (Medium):
```
I need to add user authentication to our Node.js/Express API.
- Using JWT tokens
- Must integrate with existing PostgreSQL users table
- Need both login and signup endpoints
- Should return user profile data with token
```

**If Complexity Emerges** (Full):
```
Adding JWT authentication to Node.js/Express API.

CURRENT STATE:
- Have users table in PostgreSQL with hashed passwords (bcrypt)
- Express API running on /api/* routes
- Frontend is React SPA making fetch calls

REQUIREMENTS:
- POST /api/auth/signup - create account
- POST /api/auth/login - authenticate
- Middleware to protect routes requiring auth
- JWT expiry: 7 days
- Must return user profile + token

CONSTRAINTS:
- Keep backwards compatibility with existing user records
- No third-party auth services (company policy)
- Must work with existing CORS setup

SECURITY:
- Already using bcrypt for passwords
- Need secure token storage approach
- Should validate email format

FILES:
- Database schema: /src/db/schema.sql
- User model: /src/models/User.js
- Express app: /src/app.js
```

## Session Patterns by Role

### For Product Managers
Focus on: User impact, business value, success metrics, stakeholder needs

```
Building [FEATURE] to help [USER] accomplish [GOAL].

IMPACT: [How this moves business metrics]
USERS: [Who and how many]
SUCCESS: [How we'll measure it]
SCOPE: [What's in/out for this iteration]
DEPENDENCIES: [What else needs to happen]
```

### For Developers
Focus on: Technical architecture, code quality, testing, maintainability

```
Implementing [COMPONENT] in [TECH STACK].

TECHNICAL APPROACH: [Architecture/patterns]
INTEGRATION: [How it fits existing system]
TESTING: [Coverage and strategy]
PERFORMANCE: [Requirements and benchmarks]
FUTURE: [Scalability and extensibility considerations]
```

### For Solution Consultants
Focus on: Client context, business process, customization, change management

```
Designing solution for [CLIENT] to address [BUSINESS PROBLEM].

CLIENT CONTEXT:
- Industry: [Industry and specific challenges]
- Current process: [How they work today]
- Pain points: [What's not working]
- Stakeholders: [Who needs to buy in]

SOLUTION APPROACH:
- Core capabilities: [Must-haves]
- Customization needed: [Where to adapt]
- Integration points: [Existing systems]
- Change management: [Adoption strategy]

SUCCESS CRITERIA:
- Business: [ROI, efficiency gains]
- Technical: [Performance, reliability]
- User: [Adoption, satisfaction]
```

### For Technical Writers/Designers
Focus on: Audience, clarity, completeness, discoverability

```
Creating [DOCUMENTATION/DESIGN] for [AUDIENCE].

AUDIENCE:
- Who: [User personas]
- Knowledge level: [Expertise]
- Goals: [What they're trying to do]

CONTEXT:
- How they'll find this: [Entry points]
- Related resources: [What else they need]
- Common misconceptions: [What to clarify]

STRUCTURE:
[Outline or information architecture]

EXAMPLES NEEDED:
[Specific scenarios to illustrate]
```

## Prompty-Specific Context

**For Prompt Engineering Projects:**
```
Working on [PROMPT/AGENT] for [USE CASE].

PROMPT OBJECTIVE:
[What this prompt should accomplish]

USER CONTEXT:
- Who uses it: [Persona]
- When: [Trigger/situation]
- Input format: [What user provides]
- Expected output: [Format and content]

QUALITY CRITERIA:
- Accuracy: [How precise does it need to be?]
- Tone: [Professional, casual, technical, etc.]
- Length: [Constraints]
- Edge cases: [What could go wrong?]

TESTING:
[Examples of good and bad inputs/outputs]
```

---

## Template Usage Tips

1. **Copy and customize** these templates for your needs
2. **Start simple** - use minimal context and add more if Claude asks
3. **Save reusable context** in CLAUDE.md for your project
4. **Iterate on templates** - note what works and refine
5. **Share with team** - align on context patterns

**Remember**: Context is about giving Claude the right information to make good decisions, not every piece of information possible.
