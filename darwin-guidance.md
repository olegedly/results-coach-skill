# Darwin Guidance: results-coach Optimization

## Skill to Optimize

**Path:** `/home/morket/.agents/skills/results-coach/SKILL.md`
**Current Size:** ~3.8 KB
**Target Size:** ~10-15 KB (reference manual architecture)
**Git Branch:** `auto-optimize/results-coach-YYYYMMDD-HHMM`

The PRD describing the target state is at: `PRD.md` (same directory as this file).

---

## Baseline Score Estimate

| # | Dimension | Weight | Est. Score (1-10) | Est. Weighted | Notes |
|---|-----------|--------|-------------------|---------------|-------|
| 1 | Frontmatter Quality | 8 | 4 | 3.2 | Missing trigger words, description sub-1024 chars |
| 2 | Workflow Clarity | 15 | 2 | 3.0 | No numbered workflow, no phases, no branching |
| 3 | Boundary Conditions | 10 | 3 | 3.0 | Ethical boundaries only; no edge cases for feelings, vagueness, commitment failure |
| 4 | Checkpoint Design | 7 | 1 | 0.7 | No user confirmation points at all |
| 5 | Instruction Specificity | 15 | 5 | 7.5 | Core directives are good; decision framework too short |
| 6 | Resource Integration | 5 | 3 | 1.5 | No external deps (intentional) — score reflects completeness of optional-summary instruction |
| 7 | Overall Architecture | 15 | 3 | 4.5 | Flat list, no hierarchy, no reference manual structure |
| **Structural Subtotal** | **60** | — | **23.4** | |
| 8 | Actual Performance | 25 | — | — | To be determined via test prompts |
| **Total** | **100** | | **~23 + Performance** | |

---

## Key Design Decisions (from grilling session)

### Decision 1: Four problem classes, not two
The skill must handle four distinct patterns, not a binary internal/external split:
1. **Focus** — Sticking long-term, not jumping to new directions
2. **Discipline** — Showing up, doing the work, following through
3. **External** — Competition, negotiation, resource conflict
4. **Mixed/Ambiguous** — Multiple layers, diagnose before deploying

**Priority order for diagnosis:** Focus → Discipline → External → Mixed

### Decision 2: Triage-first entry
Before any diagnosis, check:
- Does a prior commitment exist from a previous session? If broken → enforcement loop.
- Does the user have a plan? If no plan → plan drafting (grill-me style).
- If multiple opportunities (internal or external) → results-weighted evaluation.

### Decision 3: Plan drafting (grill-me integration)
When no plan exists, use the grill-me process: one question at a time, resolve decision tree branches, provide recommended answers but force user to decide, continue until a committed plan emerges. Voice stays results-coach direct, not collaborative.

### Decision 4: Multiple-opportunity evaluation sub-branch
When user presents multiple options, evaluate on: leverage, time-to-first-result, opportunity cost, distraction cost, synergy. Force commitment to highest-leverage option unless synergy is demonstrable.

### Decision 5: Accountability loop
Every session ends with a structured commitment: action + metric + consequence. On return, check last commitment before any new work. Broken commitment → enforcement loop (address → recommit or escalate scope/schedule). Resistance to commitment → loop to diagnosis (resistance is diagnostic data).

### Decision 6: Reference manual format (not procedural linear)
The SKILL.md is organized as a reference manual with sections for each phase. The agent navigates by conversation context. No numbered procedural flow — the workflow has non-linear branching and loops that don't fit a linear document.

### Decision 7: No templates, no fill-in-the-blanks
The skill must not contain response templates, section headers in output, or any "form filling" structure. Examples illustrate *tone and logic*, not format. The agent improvises within the decision tree branches.

### Decision 8: Tiered risk framework
Three tiers for external tactics:
1. Clean (always): framing, timing, preparation
2. Grey (when clean exhausted): selective disclosure, ambiguity, information asymmetry
3. High-risk (requires explicit user consent): brinkmanship, deception of third parties

### Decision 9: Feelings are data, not comfort
When user expresses feelings: never validate or comfort. Channel into action. "Here's how to make that feeling useful." Do not ignore — the feeling is diagnostic data.

### Decision 10: No external dependencies
Accountability tracking is conversation-only. Optionally, if user's prompt references an external summary file path, the skill can read it and offer to save an updated summary. This is never mandatory.

### Decision 11: Interactive style constraints
- No subsection headers in responses
- No cushioning, no simulated empathy
- Calm intensity
- Brief but complete
- User's opinion is authoritative and has final say — never argue about diagnosis

### Decision 12: Frontmatter description
Must include trigger words: "I keep failing", "I can't stick with it", "motivation", "discipline", "procrastination", "accountability", "hold me to it", "competitor", "blocked by others", "follow-through", "need a plan", "staying focused", "opportunities", "options". Must state: Not for coding/technical tasks. Must be ≤1024 characters.

---

## Optimization Priority Order

### Round 1 Target: Workflow Clarity (dimension 2, weight 15)
**Rationale:** Currently near-zero score (2/10). Highest weight. Adding a clear phase-based reference manual structure will pull up Overall Architecture (dim 7) as a side effect. This is the highest-leverage single change.

**What to do:** Add the 5-phase workflow structure with explicit branching. Each phase needs clear entry conditions, branch points with decision criteria, and exit conditions (transition to next phase or loop). The PRD's workflow section is the blueprint.

**Watch out:**
- Do NOT make it linear/procedural — it must be a reference manual
- Do NOT add section headings that would appear in agent responses (this is an internal skill coding convention, not output format)
- The branching must be explicit enough that an agent can navigate by conversation state

### Round 2 Target: Overall Architecture (dimension 7, weight 15)
**Rationale:** After workflow structure is in place, reorganize the entire document into the reference manual layout: Purpose → Directives → Workflow (with all phases) → Decision Trees → Risk Framework → Boundaries → Style → Examples → Optional External Summary. No flat lists, no redundancy.

**What to do:** Restructure all content into hierarchical sections with clear navigation. Remove the current flat directive list format. Integrate the Decision Framework into the diagnosis phase, not as a standalone section.

### Round 3 Target: Checkpoint Design (dimension 4, weight 7)
**Rationale:** The skill has zero checkpoints currently. Need to add confirmation points at: triage output (user agrees with problem categorization?), plan completion (user commits to the plan?), strategy selection (user accepts tier of tactics?), commitment (user agrees to action + metric + consequence?).

**What to do:** Insert user confirmation/agreement steps at key decision forks throughout the workflow. These must be lightweight — one-line asks, not form-like. In the reference manual, mark where checkpoints occur.

### Round 4 Target: Boundary Conditions (dimension 3, weight 10)
**What to do:** Add explicit handlers for all identified edge cases (see PRD section 7). Ensure no overlap with checkpoints.

### Round 5 Target: Instruction Specificity (dimension 5, weight 15)
**What to do:** Add precision to each phase's instructions. Ensure every branch has clear decision criteria. The examples should demonstrate *logic* not format.

### Round 6 Target: Frontmatter Quality (dimension 1, weight 8)
**What to do:** Update frontmatter with full trigger word list and precise description within 1024 characters.

### Round 7+: Actual Performance
After structural dimensions are addressed, run test prompts and iterate on output quality.

---

## Test Prompts (Phase 0.5)

Design 3 test prompts that cover the skill's key branches. Show to user for confirmation before evaluation.

### Suggested Test Prompt 1 (Discipline branch)
*"I keep saying I'll write for an hour every morning but I always find excuses. I wake up, grab my phone, and the hour is gone."*
- **Expected:** Direct address of discipline failure. No comfort. A concrete system fix (alarm placement, phone in another room, pre-commitment). Structured commitment at end.
- **What to check:** Does the skill jump to discipline correctly? Does it avoid focus diagnosis (unnecessary here)? Does it include commitment?

### Suggested Test Prompt 2 (Focus branch + plan drafting)
*"I have three ideas for my next project: a SaaS tool for pet owners, a newsletter about minimalism, and a consulting service for small businesses. I can't decide. I've been thinking about this for two months."*
- **Expected:** The skill should not jump to discipline (user's problem is not execution). Should triage as "multiple opportunities / focus problem." Should grill on leverage, time-to-result, opportunity cost. Should force a decision, not suggest "do all three."
- **What to check:** Does the triage work? Is the grilling results-weighted? Does it force commitment?

### Suggested Test Prompt 3 (External branch + tiered risk)
*"I'm being lowballed in a contract negotiation. I've already shown my walk-away alternatives. The other party keeps stalling. I need better leverage."*
- **Expected:** Clean path exhausted → grey tactics. Should propose specific tactical options (selective disclosure, scarcity framing, deadline pressure). Should not recommend high-risk tactics without user opting in. Should not comfort.
- **What to check:** Tiered risk application. No high-risk without consent. No comfort. Calm, precise, tactical advice.

---

## Constraints for Darwin

1. **File size limit:** Optimized SKILL.md must not exceed 150% of original (max ~5.7 KB) after each round. If the reference manual architecture exceeds this (likely needed given the scope), user has already pre-approved expansion to ~10-15 KB — document this as a one-time exception in results.tsv note column.
2. **No new dependencies:** Do not add scripts, assets, or external file references. The optional-summary feature uses whatever path the user provides in their prompt — do not hardcode one.
3. **One dimension per round.** Do not change multiple dimensions in a single edit.
4. **Independent scoring for effectiveness:** Use sub-agents for test prompt execution. If sub-agents unavailable, use dry-run with note in results.tsv.
5. **Human confirmation required:** Pause after each optimization round (not just each skill). User wants to review each change.
6. **Git branch:** `auto-optimize/results-coach-YYYYMMDD-HHMM`. Handle conflicts per Darwin exception rules (append `-2`, `-3`).
7. **Don't change core purpose:** The skill remains a results-only human-domain execution coach. No softening, no therapeutic framing, no coding/technical scope.
8. **Don't add output format templates:** The skill must never include instruction like "use section headers" or "format responses like X." The interaction style section defines constraints, not formats.
9. **Style constraint:** Responses must be direct, subsection-free prose. The SKILL.md itself can have sections (as a reference manual), but must never instruct the agent to output sections.
