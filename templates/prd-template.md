# PRD Template

> **How to use:** Copy this template for your feature. Delete sections that don't apply. Expand as the PRD matures — a Team Kickoff PRD is 300-500 words; a Launch Readiness PRD is 1500-2000 words. Expand as you learn, not before.
>
> For guided creation with automatic context from your workspace, run `/prd-draft`.

---

## Meta

| Field | Value |
|-------|-------|
| **Feature** | [Name] |
| **DRI (PM)** | [Your name] |
| **Stage** | Draft / Team Kickoff / Planning Review / XFN Kickoff / Solution Review / Launch Readiness / Impact Review |
| **Last Updated** | [Date] |
| **Status** | Draft / In Review / Approved / Shipped |
| **Links** | [Figma]() · [Jira Epic]() · [Prototype]() · [Dashboard]() |

---

## Gate: Are We Solving a Real Problem?

> **Complete this before writing anything else.** If you can't answer yes with evidence, stop and go do more discovery.

- [ ] I can name the specific user(s) who have this problem
- [ ] I have at least 2 sources of evidence (quotes, data, sessions)
- [ ] The problem exists today without our help (not a "nice to have")
- [ ] Solving this supports our current strategy / quarter priorities

---

## Discovery

### Who is the user?
[Role, context, what they're trying to accomplish — specific, not generic]

### What's their problem and impact?
[Describe the problem and what it costs them: time, margin, trust, workflow friction]

### Frequency / pain / scale
- How often does this happen?
- How painful / inconvenient on a scale of annoyance to workflow-blocker?
- How many users are impacted?

### Evidence & Insights
[What tells us this is real? Be specific about source and date.]

| Evidence | Source | Date |
|----------|--------|------|
| "[Customer quote]" | [Who, Company] | [Date] |
| [Data point or observation] | [Feedback log / Mixpanel / Gong] | [Date] |
| [Sales signal] | [Who] | [Date] |

### Alternatives / workarounds today
[Without our help, what are users doing? Spreadsheets, manual steps, skipping entirely?]

### What are competitors doing?
[How do competitors solve this — or not? Reference competitive-analysis-april2026.md where relevant.]

---

## Define / Strawman

### Hypothesis
If we [do this specific thing], then [this user outcome] will happen, because [assumption about user behavior or market reality that could be wrong].

### Non-Goals
> Max 3. Each needs a "why" — otherwise it's not a real non-goal.

- [We are NOT doing X] — because [reason]
- [We are NOT doing Y] — because [reason]

### User Journey (not solution-specific)
[How does a user solve this problem today — what's happening online and offline, step by step?]

Link to: [Diagram or list]

### Potential Solutions + Tradeoffs

| Approach | Key Tradeoff | Effort | Recommended? |
|----------|-------------|--------|--------------|
| [Option A] | [What you gain vs. give up] | S/M/L | Yes / No |
| [Option B] | [What you gain vs. give up] | S/M/L | Yes / No |

### Preliminary Success Metrics
[How will we know this actually solved the user problem?]

**Primary metric:**
- Metric: [name]
- Baseline: [current value]
- Target: [goal]

**Guardrail metrics** (must not harm):
- [Metric]: [acceptable range]

**Kill criteria:**
If [specific condition], we will [rollback / pause / iterate].

### Constraints / Dependencies / Open Issues
[Roadblocks, realities, and dependencies that limit ambition. What do we still need to figure out? What spikes does engineering need?]

- [ ] [Open question or spike] — @[owner]

---

## Solution Design

> *Complete this section once the strawman has been reviewed and directionally approved.*

### Summary
[1-2 sentences. What exactly are we committing to?]

### Use Cases

**Use case 1:** [Persona] doing [task] in [context]

**Use case 2:** [Persona] doing [task] in [context]

### Functional Requirements

| # | Requirement | Notes |
|---|-------------|-------|
| 1 | | |
| 2 | | |

### AI Behavior Contract
> *Include for AI/ML features (e.g., Bolt). Delete for non-AI features.*

| Dimension | Specification |
|-----------|--------------|
| **Primary Task** | summarize / extract / classify / generate / route |
| **Inputs Available** | [fields, context, tools, RAG sources] |
| **Constraints** | [brand voice, privacy rules, compliance] |
| **Disallowed** | [PII echo, policy violations] |
| **Latency Budget** | P50: [X]ms / P95: [Y]ms |

| Scenario | User Input | Expected Output | Rejection Criteria |
|----------|------------|-----------------|-------------------|
| Happy path | | | N/A |
| Edge case | | | |
| Should reject | | | |

### Mockups / Wireframes
[Link to Figma or embed]

### User / Usability Feedback & Insights
[What did we learn from usability sessions or beta testing on this design?]

### Architecture
[Technical approach, data model changes, integration points — high level]

### Edge Cases
- [Edge case]: [How we handle it]

### Permissions
Should this feature default to on / editable / viewable for all users upon launch?

[Describe default state and any role-based access rules]

### Mixpanel Events

| Event Name | Trigger | Properties |
|------------|---------|------------|
| [event] | [when fired] | [key properties to capture] |

---

## Deliver

### Rollout Approach
[ ] A/B Test  [ ] Phased Rollout  [ ] Feature Flag  [ ] Full Launch

| Phase | Audience | Pass Criteria |
|-------|----------|---------------|
| Phase 1 | [who, % or segment] | [metrics to hit before expanding] |
| Phase 2 | [expand to] | [metrics to hit] |
| GA | All users | [steady-state monitoring] |

### Dependencies on Other Teams
[What do you need from Engineering, Design, CS, Sales, Data, or external teams before or during delivery?]

### Delivery Slices

| Slice | Description | Exit Criteria |
|-------|-------------|---------------|
| 1 | | |
| 2 | | |

---

## Launch

### Launch Opinion
Beta needed? If yes, why and with whom?

[Description of launch approach and rationale]

### SKU / Demo Flow
The SKU(s) used to demo this feature: [describe]

[Step-by-step demo flow or link]

### What Does Sales Need?
[Battle card updates, talk tracks, objection handling, competitive positioning]

### User Discovery & Understanding
How will users find and understand this feature?

- In-product: [tooltip, modal, banner, empty state]
- Product Fruits tour needed? [ ] Yes  [ ] No — [rationale]

### What Does Customer Success Need?
[Communication to existing customers, migration guidance, support documentation]

### What Does Marketing Need?
[Release notes, blog post, customer announcement, social content]

---

## Review

> *Complete this 4-6 weeks post-launch.*

### Key Learnings
- [What worked]
- [What didn't]
- [What surprised us]

### Next Iteration Ideas
- [Idea 1 based on what we learned]
- [Idea 2]

---

## Appendix

### Risks & Recovery

| Risk | Detection Signal | Fallback | Kill Switch Owner |
|------|-----------------|----------|-------------------|
| [e.g., adoption lower than expected] | [Mixpanel event rate < X] | [iterate on onboarding] | [PM] |
| [e.g., performance degradation] | [latency spike > Xms] | [disable feature flag] | [Eng lead] |

### Impact Sizing

| Funnel Stage | Users | Drop-off Reason |
|-------------|-------|-----------------|
| See feature | | — |
| Eligible | | |
| Engage | | |
| Complete | | |

### Alternatives Considered
- [Alternative A]: Not doing because [reason]
- [Alternative B]: Not doing because [reason]

### Changelog

| Date | Change | Who |
|------|--------|-----|
| | | |

---

## PRD Quality Checklist

> Self-review before sharing. Check items relevant to your current stage.

### Discovery / Kickoff
- [ ] Problem defined in 1-2 sentences with specific user named
- [ ] At least 2 evidence sources (quotes, data, sessions)
- [ ] Current workarounds described
- [ ] Competitive landscape referenced
- [ ] Non-goals defined with explicit "why"
- [ ] Hypothesis includes "because" clause

### Solution Review
- [ ] Use cases cover primary personas
- [ ] Functional requirements complete
- [ ] Edge cases documented
- [ ] Mixpanel events specified
- [ ] Permissions / default state defined
- [ ] Rollout approach chosen with pass criteria
- [ ] Risks identified with fallback plans

### Launch Readiness
- [ ] Demo SKU / flow documented
- [ ] Sales enablement materials identified
- [ ] Product Fruits tour decision made
- [ ] CS communication plan ready
- [ ] Kill criteria and rollback plan confirmed
- [ ] Guardrail metrics defined
- [ ] All engineering concerns resolved
- [ ] Tickets created and estimated

### Impact Review (post-launch)
- [ ] Primary metric result vs. target documented
- [ ] Key learnings captured
- [ ] Next iteration ideas logged
