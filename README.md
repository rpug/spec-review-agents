# Spec Review Agent Families

Three agent families for writing, reviewing, and stress-testing product specifications. Each addresses a different phase of the spec lifecycle.

---

## Choosing the Right Family

| | **SpecSquad** | **Spec RBP** | **Socratic Spec RBP** |
|---|---|---|---|
| **Use when** | Drafting a new spec from scratch | Validating a finished/near-finished spec | Clarifying an ambiguous or exploratory spec |
| **Entry point** | `specsquad-team-lead` | `spec-review-orchestrator` | `socratic-spec-review-orchestrator` |
| **Tone** | Collaborative, constructive | Adversarial, stress-test | Dialogue-driven, exploratory |
| **Human gates** | Yes — scope approval before writing | None | None |
| **Primary output** | `FINAL-{name}.FUNCTIONAL.md` | `purple-synthesis.md` per spec | `socratic-purple-synthesis.md` per spec |
| **Input format** | Brief + optional codebase path | Any markdown spec file(s) | Any markdown spec file(s) |

---

## SpecSquad — Collaborative Spec Drafting

**Entry point:** `claude --agent specsquad-team-lead`

A 5-agent team that takes a brief and produces a publication-ready `FUNCTIONAL.md` spec through two full rounds of structured feedback. The human approves the scope before any writing begins.

### Agents

| Agent | Role |
|---|---|
| `specsquad-team-lead` | Orchestrator. Manages sequencing, spawns and disbands the team. Does not write or review specs. |
| `specsquad-writer-technical-product-owner` | Author. Writes the spec, accepts/rejects reviewer feedback with documented reasoning, owns all product decisions. |
| `specsquad-peer-technical-product-owner` | Peer reviewer. Pressure-tests for business grounding, succinctness, and template compliance. |
| `specsquad-voice-of-engineering` | Engineering reviewer. Stress-tests for ambiguity, internal consistency, edge cases, scope creep, and implementation complexity. |
| `specsquad-voice-of-ux` | UX reviewer. Validates design completeness, prose design detection, information architecture, and actor-specific experiences. |

### Workflow

```
Step 0  Setup — collect brief, create run directory, spawn team
Step 1  Rev 1 draft — scope analysis (human approves), write rev1-{name}.FUNCTIONAL.md
Step 2  Rev 1 review — Peer, Engineering, UX review in parallel
Step 3  Rev 1 response + Rev 2 draft — writer documents accepts/rejects, writes rev2
Step 4  Rev 2 review — all three reviewers run in parallel
Step 5  Rev 2 response + final — writer finalizes FINAL-{name}.FUNCTIONAL.md
Step 6  Summary + disband — team lead writes specsquad-summary-{name}.md
```

### Output files

```
{run-dir}/
  rev1-{name}.FUNCTIONAL.md
  rev1-peer-feedback-{name}.md
  rev1-engineering-feedback-{name}.md
  rev1-ux-feedback-{name}.md
  rev1-writer-response-{name}.md
  rev2-{name}.FUNCTIONAL.md
  rev2-peer-feedback-{name}.md
  rev2-engineering-feedback-{name}.md
  rev2-ux-feedback-{name}.md
  rev2-writer-response-{name}.md
  FINAL-{name}.FUNCTIONAL.md
  specsquad-summary-{name}.md
```

---

## Spec RBP — Adversarial Spec Review

**Entry point:** `claude --agent spec-review-orchestrator`

A 3-agent adversarial review system. Red Team challenges, Blue Team defends, Purple Team synthesizes. Runs two rounds and produces implementation-ready recommendations. Fully automated — no human gates.

### Agents

| Agent | Role |
|---|---|
| `spec-review-orchestrator` | Orchestrator. Creates team, manages phased sequencing. |
| `spec-red-team-challenger` | Challenger. Stress-tests for ambiguity, contradictions, missing requirements, hidden complexity. Evaluates Blue's Round 2 responses. |
| `spec-blue-team-defender` | Defender. Interprets spec charitably, defends intent and feasibility, rebuts Red critiques. Acknowledges valid criticisms — does not defend indefensible positions. |
| `spec-purple-team-synthesizer` | Synthesizer. Reconciles both perspectives, separates misunderstandings from real defects, produces must-fix / should-fix / can-defer priorities and a revised spec draft. |
| `spec-review-engineer` | Static resource (not spawned). Provides a 7-point engineering analysis framework on demand: scope, clarity, completeness, data/state, integration, non-functional requirements, and ambiguity. |

### Workflow

```
Phase 0  Setup — create team "rbp-spec-review", create output directory
Phase 1  Red Round 1 + Blue Round 1 (parallel) — independent analysis of each spec
Phase 2  Blue Round 2 — reads Red's R1 output, writes rebuttals
Phase 3  Red Round 2 — evaluates quality of Blue's responses
Phase 4  Purple synthesis — reconciles all rounds into final recommendations
```

### Output files (per spec)

```
{output-dir}/
  red-r1.md
  blue-r1.md
  blue-r2.md
  red-r2.md
  purple-synthesis.md
```

---

## Socratic Spec RBP — Dialogue-Driven Spec Review

**Entry point:** `claude --agent socratic-spec-review-orchestrator`

A Socratic variant of the RBP review. Instead of asserting positions, Red Team asks probing questions and evaluates the quality of Blue's answers. Better for exploratory specs, cross-functional alignment, or early-stage ideation where adversarial framing would be premature.

### Agents

| Agent | Role |
|---|---|
| `socratic-spec-review-orchestrator` | Orchestrator. Creates team "socratic-rbp-spec-review", manages 5-phase workflow. |
| `socratic-spec-red-team-challenger` | Questioner. Asks probing questions about what's unclear, contradictory, missing, or risky. Round 2 rates the quality of Blue's answers. |
| `socratic-spec-blue-team-defender` | Responder. Answers every question thoroughly. Cannot dismiss questions — must answer or identify what remains unresolved. |
| `socratic-spec-purple-team-synthesizer` | Synthesizer. Converts the Q&A dialogue into implementation-ready clarifications. Surfaces the top unanswered/dodged questions that must be resolved before implementation. |

### Workflow

```
Phase 0  Setup — create team, create output directory
Phase 1  Red Round 1 + Blue Round 1 (parallel) — Red generates questions, Blue prepares initial context
Phase 2  Blue Round 2 — reads Red's questions, writes detailed answers
Phase 3  Red Round 2 — evaluates answer quality (complete / evasive / partial / unresolved)
Phase 4  Purple synthesis — distills Q&A into clarifications and top open questions
```

### Output files (per spec)

```
{output-dir}/
  socratic-red-r1.md       (questions)
  socratic-blue-r2.md      (answers)
  socratic-red-r2.md       (answer quality evaluation)
  socratic-purple-synthesis.md
```

---

## Quick Start

```bash
# Draft a new spec from a brief
claude --agent specsquad-team-lead

# Run adversarial review on an existing spec
claude --agent spec-review-orchestrator

# Run Socratic dialogue review on an ambiguous spec
claude --agent socratic-spec-review-orchestrator
```

All agents live in `~/.claude/agents/` as markdown configuration files.
