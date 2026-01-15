# Quick Setup Guide

Get started with AI-Human Attribution Tracking in 5 minutes.

## Installation

### Step 1: Copy to Your Project

```bash
# Option A: Copy entire skill folder
cp -r ai-human-attribution-skill your-project/

# Option B: Just copy the attribution template
cp ai-human-attribution-skill/templates/ATTRIBUTION.md.template your-project/AI-HUMAN-ATTRIBUTION.md
```

### Step 2: Initialize the Attribution File

Edit `AI-HUMAN-ATTRIBUTION.md`:

```markdown
# AI-Human Attribution Log

**Project**: My Awesome Project
**Started**: 2025-01-15
**Last Updated**: 2025-01-15
```

### Step 3: Add to README

Add to your project's `README.md`:

```markdown
## Attribution

This project uses AI-assisted development with ethical attribution tracking.
See [AI-HUMAN-ATTRIBUTION.md](./AI-HUMAN-ATTRIBUTION.md) for details.
```

### Step 4: Add to .gitignore (Optional)

If you want to keep attribution private:

```bash
echo "AI-HUMAN-ATTRIBUTION.md" >> .gitignore
```

Or keep it public (recommended for transparency):

```bash
# Don't add to .gitignore - commit it!
git add AI-HUMAN-ATTRIBUTION.md
git commit -m "Add AI-human attribution tracking"
```

## Usage with Claude Code

### Activate the Skill

**Method 1: Import in Settings**
1. Open Claude Code
2. Settings → Skills
3. Import Skill
4. Select `ai-human-attribution-skill/SKILL.md`

**Method 2: Reference Directly**
When starting a conversation:
```
Please use the attribution tracking framework from
./ai-human-attribution-skill/SKILL.md
```

### Example Session

```
You: I want to add user authentication to my app

Claude: 📊 Attribution tracking active.

Before I begin, let's clarify roles:

1. Do you have a specific approach in mind?
   [ ] Yes, I'll guide you (You: Principal)
   [ ] No, you lead (AI: Principal)
   [ ] We'll figure it out together (Equal)

2. What's your vision for auth?
   [Brief description]

This will be logged to AI-HUMAN-ATTRIBUTION.md
```

## Quick Reference

### Role Levels

| Role | Meaning |
|------|---------|
| **Principal** | You/AI led, decided, created |
| **Support** | You/AI assisted, executed |
| **Equal** | Joint collaboration |
| **None** | No participation |

### Development Phases

1. **Conceptualization** 💡 - Ideas, vision
2. **Analysis** 🔍 - Architecture, research
3. **Implementation** 🛠️ - Coding
4. **Validation** ✅ - Testing, review

### Entry Template

```markdown
### YYYY-MM-DD: Feature Name

**Phase**: [Phases involved]

| Role | Human | AI |
|------|-------|-----|
| Conceptualization  | [Role] - [What you did] | [Role] - [What AI did] |
| Analysis           | [Role] - [What you did] | [Role] - [What AI did] |
| Implementation     | [Role] - [What you did] | [Role] - [What AI did] |
| Validation         | [Role] - [What you did] | [Role] - [What AI did] |

**Deliverables**:
- ✅ [What was built]

**Tools Used**: [Tools]
**Human Time**: ~[Time] ([Activities])
**AI Time**: ~[Time] ([Activities])
**Commit**: [hash]

**Notes**:
- [Context]
```

## Verification

### Check It's Working

After your first task with Claude Code:

```bash
# View the attribution file
cat AI-HUMAN-ATTRIBUTION.md

# You should see a new entry like:
### 2025-01-15: My First Feature
...
```

### Common Issues

**Issue**: Claude doesn't ask about attribution
- **Fix**: Make sure skill is imported in Claude Code settings
- **Alt**: Explicitly mention "use attribution tracking" in your prompt

**Issue**: Attribution file not updated
- **Fix**: Check file permissions
- **Fix**: Ensure path is correct: `./AI-HUMAN-ATTRIBUTION.md`

**Issue**: Don't know what role to claim
- **Fix**: When in doubt, use "Equal" or be honest about AI helping
- **Guideline**: If AI wrote most code → AI: Principal, You: Support

## Next Steps

1. ✅ **Set up** attribution file
2. ✅ **Link** in README
3. ✅ **Activate** skill in Claude Code
4. 📖 **Read** [TEMPLATE_USER_GUIDE.md](./TEMPLATE_USER_GUIDE.md) for detailed usage
5. 🚀 **Start** tracking your AI collaborations!

## Tips for Success

### Do's ✅

- **Be honest** about AI contributions
- **Update regularly** (after each feature ideally)
- **Include context** in notes
- **Link commits** for traceability
- **Share publicly** to normalize ethical AI use

### Don'ts ❌

- **Downplay AI** contributions
- **Skip updates** (gets harder to reconstruct later)
- **Be vague** ("AI helped" is too general)
- **Forget timestamps** (date matters)
- **Overthink** roles (when in doubt, choose Equal)

## Examples

See real-world examples:
- [Template Entry](./templates/ATTRIBUTION.md.template)
- [User Guide Scenarios](./TEMPLATE_USER_GUIDE.md#common-scenarios)

## Support

- 📖 **Documentation**: [README.md](./README.md)
- 📚 **User Guide**: [TEMPLATE_USER_GUIDE.md](./TEMPLATE_USER_GUIDE.md)
- 🔧 **API Reference**: [TEMPLATE_API_REFERENCE.md](./TEMPLATE_API_REFERENCE.md)
- 💬 **Issues**: [GitHub Issues](https://github.com/your-repo/issues)

---

**You're ready to track AI collaborations ethically! 🎯**

Start your first tracked task now.
