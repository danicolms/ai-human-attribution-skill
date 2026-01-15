# AI-Human Attribution Tracking - API Reference

Technical specification for the AI-Human Attribution Tracking system.

## Table of Contents

1. [Data Structures](#data-structures)
2. [File Format](#file-format)
3. [Calculation Algorithms](#calculation-algorithms)
4. [Integration Points](#integration-points)
5. [Validation Rules](#validation-rules)
6. [Extensibility](#extensibility)

---

## Data Structures

### AttributionEntry

```typescript
interface AttributionEntry {
  // Metadata
  id: string;              // YYYY-MM-DD-feature-name (kebab-case)
  date: string;            // ISO 8601 date (YYYY-MM-DD)
  title: string;           // Human-readable feature name
  phase: Phase[];          // Which phases were involved

  // Attribution matrix (required)
  matrix: AttributionMatrix;

  // Outputs
  deliverables: Deliverable[];
  tools: Tool[];

  // Metrics
  humanTime: TimeEstimate;
  aiTime: TimeEstimate;
  commit: string;          // Git commit hash

  // Context
  notes: string;
}

type Phase = 'Conceptualization' | 'Analysis' | 'Implementation' | 'Validation';

interface AttributionMatrix {
  conceptualization: RoleDistribution;
  analysis: RoleDistribution;
  implementation: RoleDistribution;
  validation: RoleDistribution;
}

interface RoleDistribution {
  human: RoleLevel;
  ai: RoleLevel;
}

type RoleLevel = 'Principal' | 'Support' | 'Equal' | 'None';
```

### RoleLevel Weights

```typescript
const ROLE_WEIGHTS: Record<RoleLevel, number> = {
  Principal: 3,    // Primary decision-maker, creator
  Support: 1,      // Helper, executor
  Equal: 2,        // Balanced collaboration
  None: 0,         // No participation
};
```

### Phase Weights (Optional Customization)

```typescript
const DEFAULT_PHASE_WEIGHTS: Record<Phase, number> = {
  Conceptualization: 1.5,  // Ideas often weigh more
  Analysis: 1.0,
  Implementation: 1.0,
  Validation: 1.0,
};
```

### TimeEstimate

```typescript
interface TimeEstimate {
  amount: number;    // Numeric estimate
  unit: 'minutes' | 'hours' | 'days';
  activities: string[];  // What was done
}

// Example:
{
  amount: 2,
  unit: 'hours',
  activities: ['design', 'implementation', 'testing']
}
```

### Deliverable

```typescript
interface Deliverable {
  status: 'completed' | 'partial' | 'planned';
  description: string;
}

// Example:
{
  status: 'completed',
  description: 'User authentication with JWT'
}
```

### Tool

```typescript
interface Tool {
  name: string;
  version?: string;
  purpose: string;
}

// Example:
{
  name: 'Claude Code',
  version: 'Sonnet 4.5',
  purpose: 'Code generation and debugging'
}
```

---

## File Format

### AI-HUMAN-ATTRIBUTION.md Structure

```markdown
# AI-Human Attribution Log

[Project metadata]

## Project Contributions

[Overall attribution breakdown]

## Role Definitions

[Framework explanation]

## Detailed Contribution Log

### YYYY-MM-DD: Feature Name

[Attribution entry]

### YYYY-MM-DD: Another Feature

[Attribution entry]

...
```

### Markdown Format Specification

**Header Section:**
```markdown
# AI-Human Attribution Log

**Project**: [Project Name]
**Started**: [Start Date]
**Last Updated**: [Last Update Date]
```

**Project Contributions Section:**
```markdown
## Project Contributions

**Last Updated**: [Date]

### Overall Project Attribution

[Visual breakdown]

[Attribution matrix for entire project]

[Percentage breakdown]
```

**Entry Format:**
```markdown
### YYYY-MM-DD: [Feature Name]

**Phase**: [Comma-separated phases]

| Role | Human Contribution | AI Contribution |
|------|-------------------|------------------|
| Conceptualization  | [Role] - [Brief description] | [Role] - [Brief description] |
| Analysis           | [Role] - [Brief description] | [Role] - [Brief description] |
| Implementation     | [Role] - [Brief description] | [Role] - [Brief description] |
| Validation         | [Role] - [Brief description] | [Role] - [Brief description] |

**Deliverables**:
- [✅/⚠️/📋] [Deliverable description]

**Tools Used**: [Tool list]
**Human Time**: ~[Amount] [Unit] ([Activities])
**AI Time**: ~[Amount] [Unit] ([Activities])
**Commit**: [hash]

**Notes**:
- [Context about decisions]
- [Challenges encountered]
- [Lessons learned]
```

---

## Calculation Algorithms

### Overall Attribution Calculation

```typescript
interface ProjectStats {
  humanPercent: number;
  aiPercent: number;
  phaseBreakdown: AttributionMatrix;
}

function calculateOverallAttribution(
  entries: AttributionEntry[],
  phaseWeights: Record<Phase, number> = DEFAULT_PHASE_WEIGHTS
): ProjectStats {
  let totalHumanScore = 0;
  let totalAIScore = 0;
  let phaseHumanScores = { conceptualization: 0, analysis: 0, implementation: 0, validation: 0 };
  let phaseAIScores = { ...phaseHumanScores };

  for (const entry of entries) {
    for (const phase of entry.phase) {
      const weight = phaseWeights[phase];
      const humanRole = entry.matrix[phase.toLowerCase() as keyof AttributionMatrix].human;
      const aiRole = entry.matrix[phase.toLowerCase() as keyof AttributionMatrix].ai;

      totalHumanScore += ROLE_WEIGHTS[humanRole] * weight;
      totalAIScore += ROLE_WEIGHTS[aiRole] * weight;

      phaseHumanScores[phase.toLowerCase()] += ROLE_WEIGHTS[humanRole] * weight;
      phaseAIScores[phase.toLowerCase()] += ROLE_WEIGHTS[aiRole] * weight;
    }
  }

  const total = totalHumanScore + totalAIScore;

  return {
    humanPercent: (totalHumanScore / total) * 100,
    aiPercent: (totalAIScore) * 100,
    phaseBreakdown: {
      conceptualization: determineRole(phaseHumanScores.conceptualization, phaseAIScores.conceptualization),
      analysis: determineRole(phaseHumanScores.analysis, phaseAIScores.analysis),
      implementation: determineRole(phaseHumanScores.implementation, phaseAIScores.implementation),
      validation: determineRole(phaseHumanScores.validation, phaseAIScores.validation),
    },
  };
}

function determineRole(humanScore: number, aiScore: number): RoleLevel {
  const ratio = humanScore / (humanScore + aiScore);

  if (ratio > 0.66) return 'Principal';
  if (ratio > 0.33) return 'Equal';
  if (ratio > 0) return 'Support';
  return 'None';
}
```

### Visual Bar Generation

```typescript
function generatePercentageBar(
  humanPercent: number,
  aiPercent: number,
  width: number = 50
): string {
  const humanBlocks = Math.round((humanPercent / 100) * width);
  const aiBlocks = width - humanBlocks;

  return `Human: ${humanBlocks}%${'█'.repeat(humanBlocks)}${'░'.repeat(aiBlocks)}\n` +
         `AI:    ${aiBlocks}%${'░'.repeat(humanBlocks)}${'█'.repeat(aiBlocks)}`;
}

// Example output:
// Human: 65% ██████████████████████████████░░░░░░░░░░░░░░
// AI:    35% ░░░░░░░░░░░░░░░████████████████░░
```

---

## Integration Points

### Git Integration

**Linking Commits:**
```bash
# Get current commit hash
git rev-parse HEAD

# Add to attribution entry
**Commit**: a1b2c3d4

# Auto-link in README
[View implementation](https://github.com/user/repo/commit/a1b2c3d4)
```

**Pre-commit Hook (Optional):**
```bash
#!/bin/bash
# .git/hooks/pre-commit

# Check if AI-HUMAN-ATTRIBUTION.md is updated
if git diff --name-only | grep -q "AI-HUMAN-ATTRIBUTION.md"; then
  echo "✅ Attribution updated"
else
  echo "⚠️  Consider updating AI-HUMAN-ATTRIBUTION.md"
fi
```

### README Integration

```markdown
## Attribution

This project uses AI-assisted development with ethical attribution tracking.

**Overall Breakdown**:
- Human: 65%
- AI: 35%

See [AI-HUMAN-ATTRIBUTION.md](./AI-HUMAN-ATTRIBUTION.md) for detailed contribution logs.
```

### CI/CD Integration

**GitHub Action (Optional):**
```yaml
name: Attribution Check

on:
  pull_request:
    paths:
      - 'src/**'

jobs:
  check-attribution:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Check attribution updated
        run: |
          if git diff --name-only origin/main | grep -q "src/"; then
            if ! git diff --name-only origin/main | grep -q "AI-HUMAN-ATTRIBUTION.md"; then
              echo "::warning::Code changed but attribution not updated"
            fi
          fi
```

---

## Validation Rules

### Required Fields

Every entry must have:

```typescript
interface RequiredFields {
  date: string;           // Must be valid ISO date
  title: string;          // Non-empty
  matrix: {               // All 4 phases
    conceptualization: { human: RoleLevel, ai: RoleLevel },
    analysis: { human: RoleLevel, ai: RoleLevel },
    implementation: { human: RoleLevel, ai: RoleLevel },
    validation: { human: RoleLevel, ai: RoleLevel },
  };
  deliverables: Deliverable[];  // At least one
  tools: Tool[];           // At least one
  commit: string;          // Valid git hash (7+ chars)
}
```

### Business Logic Rules

**Rule 1: Mutual Exclusivity**
```typescript
// Both parties cannot be Principal in the same phase
function validateMatrix(matrix: AttributionMatrix): boolean {
  for (const phase of Object.values(matrix)) {
    if (phase.human === 'Principal' && phase.ai === 'Principal') {
      throw new Error('Both cannot be Principal');
    }
  }
  return true;
}
```

**Rule 2: At Least One Principal**
```typescript
// Each phase should have at least one Principal
function validatePhase(roleDist: RoleDistribution): boolean {
  if (roleDist.human !== 'Principal' && roleDist.ai !== 'Principal') {
    console.warn('No Principal in this phase - intentional?');
  }
  return true;
}
```

**Rule 3: Time Estimate Consistency**
```typescript
// Total time should be reasonable for the work
function validateTimeEstimate(
  deliverables: Deliverable[],
  humanTime: TimeEstimate,
  aiTime: TimeEstimate
): boolean {
  const totalHours = (humanTime.amount + aiTime.amount) /
    (humanTime.unit === 'minutes' ? 60 : 1);

  if (deliverables.length > 5 && totalHours < 1) {
    console.warn('Many deliverables in very short time');
  }

  return true;
}
```

**Rule 4: Commit Hash Validity**
```typescript
function validateCommit(hash: string): boolean {
  // Must be 7-40 character hex string
  const isValidHash = /^[a-f0-9]{7,40}$/.test(hash);

  if (!isValidHash) {
    throw new Error(`Invalid commit hash: ${hash}`);
  }

  return true;
}
```

---

## Extensibility

### Adding Team Members

Extend `RoleDistribution` for multi-person teams:

```typescript
interface TeamRoleDistribution {
  human: RoleLevel;
  ai: RoleLevel;
  teammates: {
    [name: string]: RoleLevel;
  };
}

// Example:
{
  human: 'Principal',
  ai: 'Support',
  teammates: {
    'Alice': 'Support',
    'Bob': 'None'
  }
}
```

### Custom Phase Weights

Projects can customize phase importance:

```typescript
// For research-heavy projects
const RESEARCH_PHASE_WEIGHTS: Record<Phase, number> = {
  Conceptualization: 2.0,  // Research is key
  Analysis: 1.5,
  Implementation: 0.8,
  Validation: 0.7,
};

// For MVP-focused projects
const MVP_PHASE_WEIGHTS: Record<Phase, number> = {
  Conceptualization: 0.8,
  Analysis: 0.8,
  Implementation: 2.0,  // Ship it fast
  Validation: 1.0,
};
```

### Custom Role Definitions

Projects can define custom roles:

```typescript
// For specialized AI tools
interface ExtendedRoleLevel extends RoleLevel {
  'DomainExpert'?: 'AI provided domain expertise';
  'Debugger'?: 'AI found/fixed bugs';
  'Optimizer'?: 'AI optimized performance';
}
```

### Export Formats

Convert attribution to other formats:

```typescript
// JSON export
function toJSON(entries: AttributionEntry[]): string {
  return JSON.stringify(entries, null, 2);
}

// CSV export
function toCSV(entries: AttributionEntry[]): string {
  const headers = ['Date', 'Title', 'Phase', 'Human Role', 'AI Role', 'Human Time', 'AI Time'];
  const rows = entries.flatMap(entry =>
    entry.phase.map(phase => [
      entry.date,
      entry.title,
      phase,
      entry.matrix[phase.toLowerCase()].human,
      entry.matrix[phase.toLowerCase()].ai,
      entry.humanTime.amount,
      entry.aiTime.amount,
    ])
  );

  return [headers, ...rows].map(row => row.join(',')).join('\n');
}

// JSON-LD for structured data
function toJSONLD(entry: AttributionEntry): object {
  return {
    '@context': 'https://schema.org',
    '@type': 'SoftwareSourceCode',
    'author': {
      '@type': 'Person',
      'name': 'Human Developer',
    },
    'contributor': {
      '@type': 'AIActor',
      'name': 'AI Assistant',
    },
    'description': entry.title,
    'dateCreated': entry.date,
  };
}
```

---

## TypeScript Types Summary

Full type definitions for implementing tools:

```typescript
// Core types
type RoleLevel = 'Principal' | 'Support' | 'Equal' | 'None';
type Phase = 'Conceptualization' | 'Analysis' | 'Implementation' | 'Validation';

// Data structures
interface AttributionEntry { /* ... */ }
interface AttributionMatrix { /* ... */ }
interface RoleDistribution { /* ... */ }
interface TimeEstimate { /* ... */ }
interface Deliverable { /* ... */ }
interface Tool { /* ... */ }
interface ProjectStats { /* ... */ }

// Utilities
const ROLE_WEIGHTS: Record<RoleLevel, number>;
const DEFAULT_PHASE_WEIGHTS: Record<Phase, number>;

// Functions
function calculateOverallAttribution(
  entries: AttributionEntry[],
  phaseWeights?: Record<Phase, number>
): ProjectStats;

function generatePercentageBar(
  humanPercent: number,
  aiPercent: number,
  width?: number
): string;

function validateMatrix(matrix: AttributionMatrix): boolean;
function validateCommit(hash: string): boolean;
```

---

## Implementation Checklist

For creating attribution tracking tools:

- [ ] Parse markdown entries into TypeScript objects
- [ ] Validate all required fields present
- [ ] Apply business logic validation rules
- [ ] Calculate overall percentages
- [ ] Generate visual ASCII bars
- [ ] Export to JSON/CSV formats
- [ ] Git integration (commit linking)
- [ ] CI/CD integration (optional checks)
- [ ] Web UI for visual editing (future)

---

## Version History

- **1.0.0** (2025-01-15): Initial specification
  - Core data structures
  - Calculation algorithms
  - Validation rules
  - Extensibility hooks

---

**For implementation questions or suggestions, please refer to the skill repository.**
