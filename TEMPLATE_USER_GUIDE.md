# AI-Human Attribution Tracking - User Guide

Complete guide for developers using the AI-Human Attribution Tracking system.

## Table of Contents

1. [Introduction](#introduction)
2. [Understanding the Framework](#understanding-the-framework)
3. [Setting Up](#setting-up)
4. [Daily Usage](#daily-usage)
5. [Reading Attribution](#reading-attribution)
6. [Best Practices](#best-practices)
7. [Common Scenarios](#common-scenarios)
8. [FAQ](#faq)

---

## Introduction

### What is AI-Human Attribution Tracking?

A systematic way to document who contributed what to your software project—you or the AI assistant. It answers questions like:

- "Did I come up with this feature, or did the AI?"
- "How much of this codebase is AI-assisted?"
- "What should I tell clients/employers about my AI usage?"

### Why Document Attribution?

**For You:**
- Build an honest portfolio
- Understand your learning journey
- Track AI's impact on your productivity

**For Teams/Clients:**
- Transparent billing (what are they paying for?)
- Trust in AI-assisted development
- Clear project history

**For the Community:**
- Normalize ethical AI usage
- Share realistic AI workflows
- Contribute to AI literacy

---

## Understanding the Framework

### The Four Roles

| Role | Symbol | Meaning | Example |
|------|--------|---------|---------|
| **Principal** | 👑 Primary | You/AI led, decided, created | You designed the architecture |
| **Support** | 🤝 Helper | You/AI assisted, executed | AI wrote your pseudocode into real code |
| **Equal** | ⚖️ Partner | Joint effort, collaborated | Pair programming session |
| **None** | ❌ Absent | No participation | You didn't test; AI didn't design |

### The Four Phases

Every feature/task goes through these phases:

1. **Conceptualization** 💡
   - Ideas, vision, requirements
   - "What should we build?"
   - Example: You decide to add user authentication

2. **Analysis** 🔍
   - Problem-solving, architecture, research
   - "How should we build it?"
   - Example: AI suggests JWT vs. session-based auth

3. **Implementation** 🛠️
   - Writing code, configuration, assets
   - "Building it"
   - Example: AI writes the auth middleware

4. **Validation** ✅
   - Testing, review, refinement
   - "Did we build it right?"
   - Example: You test and find edge cases

### The Attribution Matrix

Each task gets a matrix like this:

```
┌─────────────────────┬──────────┬──────────┐
│ Phase               │ Human    │ AI       │
├─────────────────────┼──────────┼──────────┤
│ Conceptualization   │ Principal│ Support  │
│ Analysis            │ Equal    │ Equal    │
│ Implementation      │ Support  │ Principal│
│ Validation          │ Principal│ Support  │
└─────────────────────┴──────────┴──────────┘
```

---

## Setting Up

### Initial Setup (One-Time)

1. **Create the attribution file:**
   ```bash
   touch AI-HUMAN-ATTRIBUTION.md
   ```

2. **Copy the template** (from `templates/ATTRIBUTION.md.template`)

3. **Add to your README:**
   ```markdown
   ## Attribution

   This project uses AI-assisted development with ethical attribution tracking.
   See [AI-HUMAN-ATTRIBUTION.md](./AI-HUMAN-ATTRIBUTION.md) for details.
   ```

4. **Install this skill** in Claude Code (see SKILL.md)

### For Existing Projects

1. **Audit your git history:**
   ```bash
   git log --pretty=format:"%h - %an, %ar : %s" --all
   ```

2. **Reconstruct attribution** for major features:
   - Read commit messages
   - Recall your AI usage
   - Document past work honestly

3. **Calculate initial percentages:**
   - Estimate human vs. AI effort per feature
   - Weight by complexity/effort

---

## Daily Usage

### Starting a New Task

When you ask Claude Code to help:

**Claude will ask:**
```
📊 Attribution Tracking Active

Before I begin, let's document roles:

Task: [your task description]

Please clarify:
1. Do you have a specific approach in mind?
   [ ] Yes, I'll guide you
   [ ] No, you lead
   [ ] We'll figure it out together

2. What's your role?
   [ ] Principal (I have a vision)
   [ ] Support (You're the expert)
   [ ] Equal (Pair programming)

This will be logged to AI-HUMAN-ATTRIBUTION.md
```

**You respond:**
- Be honest about your involvement
- If you copied a tutorial → say so
- If AI suggested the architecture → credit AI
- If you debugged for hours → claim that work

### During Development

Claude will note:

```
💡 Suggestion: Use React Query for data fetching
   [AI taking Principal role in Analysis phase]

✅ Decision: You chose to use React Query
   [Human taking Principal role in decision]

🔧 Implementation: AI writing React Query hooks
   [AI taking Principal role in Implementation phase]
```

### After Completion

Claude generates:

```
📝 Attribution Entry Created:

### YYYY-MM-DD: [Feature Name]

**Phase**: [Phases involved]

| Role | Human | AI |
|------|-------|-----|
| Conceptualization | Principal | Support |
| Analysis | Equal | Equal |
| Implementation | Support | Principal |
| Validation | Principal | Support |

**Deliverables**:
- ✅ [What was built]

**Tools Used**: Claude Code (Sonnet 4.5), [Other tools]
**Human Time**: ~[Time] ([Activities])
**AI Time**: ~[Time] ([Activities])
**Commit**: [hash]

**Notes**:
- [Context about decisions]
```

### Updating Project Stats

After each entry, Claude updates:

```
## Project Contributions

**Last Updated**: YYYY-MM-DD

### Overall Attribution

Human: 60% ████████████████████░░░░░░░░
AI: 40%    ░░░░░░░░░░░░░░░███████████

┌─────────────────────────┬──────────┬──────────┐
│ Phase                   │ Human    │ AI       │
├─────────────────────────┼──────────┼──────────┤
│ Conceptualization       │ Principal│ Support  │
│ Analysis                │ Equal    │ Equal    │
│ Implementation          │ Equal    │ Equal    │
│ Validation              │ Principal│ Support  │
└─────────────────────────┴──────────┴──────────┘
```

---

## Reading Attribution

### Interpreting Entries

**Example:**
```markdown
### 2025-01-15: User Authentication

| Role | Human | AI |
|------|-------|-----|
| Conceptualization | Principal | Support |
```

**Translation:**
- Human: "I decided we needed auth and how it should work"
- AI: "I answered questions about auth options"

**Another example:**
```markdown
| Implementation | Support | Principal |
```

**Translation:**
- Human: "I gave AI the requirements"
- AI: "AI wrote most of the auth code"

### Calculating Percentages

The overall percentage is weighted by:

1. **Effort per feature** (complex features count more)
2. **Phase weights** (Concept + Validation often weight more)
3. **Role levels** (Principal = 3x, Support = 1x, Equal = 2x, None = 0)

**Formula:**
```
Total Human Score = Σ(FeatureScore × PhaseWeight × RoleWeight)
Total AI Score = Σ(FeatureScore × PhaseWeight × RoleWeight)

Human % = Human Score / (Human Score + AI Score) × 100
```

---

## Best Practices

### DO ✅

- **Be honest**: If AI wrote 90% of code, say so
- **Be specific**: "AI wrote the reducer, I designed the state structure"
- **Track time**: Helps estimate future projects
- **Update regularly**: Don't batch weeks of work
- **Include context**: Notes explain why decisions were made
- **Credit AI when it saves you**: "AI found the bug in 2 min that I spent 3 hours on"

### DON'T ❌

- **Downplay AI**: Using AI is fine, just be honest
- **Overclaim**: If you just copy-pasted AI output, you're Support not Principal
- **Forget updates**: Attribution gets less accurate over time
- **Skip context**: "AI helped" is too vague
- **Ignore testing**: If you didn't test, say None in Validation

### When to Update

- **After each feature** (ideal)
- **Daily** (good balance)
- **Weekly** (minimum)
- **Before commits** (link commit hashes)

### What to Track

**Track:**
- Features ✓
- Bug fixes ✓
- Refactoring ✓
- Documentation ✓
- Configuration changes ✓
- Major decisions ✓

**Optional:**
- Small tweaks
- Typo fixes
- Minor styling

**Don't track:**
- Git operations
- File management
- Running commands

---

## Common Scenarios

### Scenario 1: You Have a Clear Vision

```
You: "Build me a React app with a dark mode toggle"

Claude: Creates app structure, writes toggle code

Attribution:
- Conceptualization: Human (Principal) - Your idea
- Analysis: AI (Principal) - AI chose Context API
- Implementation: AI (Principal) - AI wrote code
- Validation: Human (Principal) - You tested/ refined
```

### Scenario 2: AI Suggests an Approach

```
You: "How should I handle state in this app?"

Claude: "Use Zustand for simplicity"

Attribution:
- Conceptualization: Equal (Joint discussion)
- Analysis: AI (Principal) - AI suggested Zustand
- Implementation: Equal (You both wrote code)
- Validation: Human (Principal) - You tested
```

### Scenario 3: Pair Programming

```
You: "Let's build this form validation together"

[Back and forth collaboration]

Attribution:
- All phases: Equal (True pair programming)
```

### Scenario 4: AI Debugs Your Code

```
You: "This bug is driving me crazy"

Claude: Finds and fixes the bug

Attribution:
- Conceptualization: Human (Principal) - Your feature
- Analysis: AI (Principal) - AI found the issue
- Implementation: AI (Principal) - AI wrote the fix
- Validation: Human (Principal) - You verified it works
```

### Scenario 5: You Learn From AI

```
Claude: Explains a concept and writes example code

You: Adapt the learning to your project

Attribution:
- Conceptualization: Human (Principal) - Your project
- Analysis: Human (Principal) - You adapted the concept
- Implementation: Equal (AI taught, you wrote)
- Validation: Human (Principal) - Your understanding
```

---

## FAQ

### Q: Isn't tracking this tedious?

**A:** Once setup, Claude does most of the work. You just answer a few questions.

### Q: What if I'm not sure who did what?

**A:** Default to Equal (if truly collaborative) or look at git blame/chat history.

### Q: Should I share this publicly?

**A:** That's up to you. It's becoming more common and respected.

### Q: Will this make me look like a worse developer?

**A:** No. Honest AI usage is a skill. Using AI well > pretending you don't use it.

### Q: Can I change old entries?

**A:** Yes, as you remember details or find evidence. Just add a note.

### Q: What if I use multiple AI tools?

**A:** Note them all: "Tools: Claude Code, ChatGPT, Copilot"

### Q: Do clients need to see this?

**A:** It depends on your relationship. It can build trust or raise questions—use judgment.

### Q: How detailed should notes be?

**A:** Detailed enough to recall context 6 months later. Not a novel, not a tweet.

### Q: What if AI gives wrong advice?

**A:** Still credit AI for the attempt, note the error in your Validation phase.

### Q: Can I use this for team projects?

**A:** Yes! Just add more columns: Human, AI, Teammate1, Teammate2...

---

## Examples

See real-world examples in:
- `/AI-HUMAN-ATTRIBUTION.md` (this project)
- Open source projects using this skill
- [Community examples](https://github.com/discussions/ai-attribution)

---

## Need Help?

- Review `TEMPLATE_API_REFERENCE.md` for technical details
- Check the SKILL.md for quick reference
- Open an issue in the skill repository

**Happy ethical coding! 🎯**
