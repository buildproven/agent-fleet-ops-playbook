# Worksheet: Fleet Health Scorecard

**Run this weekly. 20 checks, two categories: operational and output quality.**

A fleet that passes operational checks but fails output quality checks has reliable plumbing but is producing garbage. A fleet that passes output quality but fails operational checks is producing good work by accident and will stop soon.

You need both green.

---

## How to Score

For each check: ✅ Pass | ⚠️ Warning | ❌ Fail | — N/A (not applicable to your setup)

**Week of:** _______________________________________________

---

## Part 1: Operational Checks (10 points)

### 1.1 Heartbeat Health

**Check:** Did every agent's daily heartbeat complete without failures this week?

Review your heartbeat log files and count failures.

| Agent | Heartbeats Run | Failures | Status |
|-------|---------------|---------|--------|
| | / 7 | | |
| | / 7 | | |
| | / 7 | | |
| | / 7 | | |
| | / 7 | | |

**Pass criteria:** Zero failures across all agents for the week. One failure with clean self-recovery = ⚠️. Recurring failures = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.2 Cron Job Success Rate

**Check:** Did scheduled cron jobs complete successfully this week?

| Job Name | Expected Runs | Actual Completions | Success Rate |
|----------|--------------|-------------------|-------------|
| | | | % |
| | | | % |
| | | | % |
| | | | % |
| | | | % |

**Pass criteria:** >95% success rate across all jobs. Any job at <90% = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.3 Token and Credential Health

**Check:** Are all API keys and tokens valid and not approaching expiry?

| Service/Agent | Token Type | Expiry Status | Days Until Expiry |
|---------------|-----------|--------------|------------------|
| | | | |
| | | | |
| | | | |

**Pass criteria:** No expired tokens. No tokens expiring within 7 days without a refresh plan = ⚠️. Any expired token = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.4 Escalation Volume

**Check:** How many escalations reached the human layer (L4) this week?

Number of L4 escalations: _______

**Pass criteria:** 0 L4 escalations = ✅. 1-2 with documented root cause = ⚠️. 3+ or any unresolved = ❌.

For each L4 escalation, note:
- What was the root cause?
- Has it been permanently fixed, or will it recur?

_______________________________________________
_______________________________________________

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.5 Memory File Currency

**Check:** Are agents writing to their MEMORY.md and daily memory files?

Review: when was each agent's MEMORY.md last updated? Any agent that ran tasks this week should have at least one update.

| Agent | MEMORY.md Last Updated | Daily Memory Last Updated | Status |
|-------|----------------------|--------------------------|--------|
| | | | |
| | | | |
| | | | |

**Pass criteria:** Every active agent updated memory files at least once this week. Missing updates = ⚠️ for the first week, ❌ if recurring.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.6 Data Storage Compliance

**Check:** Are all shared data files in git-controlled repos (not in `.openclaw/` or `/tmp/`)?

Spot check 5 recently written files. Verify their paths.

| File | Actual Path | Compliant? |
|------|-------------|------------|
| | | Yes / No |
| | | Yes / No |
| | | Yes / No |
| | | Yes / No |
| | | Yes / No |

**Pass criteria:** All 5 compliant = ✅. Any non-compliant = ❌ (this is a critical failure — data can be lost).

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.7 Cross-Agent Communication

**Check:** Is all agent-to-agent communication happening via `sessions_spawn` (not channel posts)?

Review this week's discord logs. Are there any posts that look like one agent trying to communicate with another via a channel post?

Evidence reviewed: _______________________________________________

**Pass criteria:** No evidence of agents posting to channels expecting agent responses. Any instance = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.8 Silence Rule Compliance

**Check:** Are agents staying silent unless posting for P0s or direct responses?

Review this week's Discord posts by each agent. Count posts that were not P0 alerts, not responses to direct human questions, and not in the report window.

| Agent | Posts This Week | Unnecessary Posts | Status |
|-------|---------------|-------------------|--------|
| | | | |
| | | | |
| | | | |

**Pass criteria:** Zero unnecessary posts = ✅. 1-2 borderline = ⚠️. Any clear status posts nobody asked for = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.9 API Cost Trend

**Check:** Is API spending tracking within expected range?

This week's spend: $_______
Last week's spend: $_______
Monthly budget: $_______
% of monthly budget used (week ___ of 4): _______%

**Pass criteria:** On pace or under budget = ✅. Within 20% over budget with explanation = ⚠️. Over budget with no explanation = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 1.10 Self-Heal Effectiveness

**Check:** Did agents actually self-heal, or did they escalate prematurely?

Review escalations this week. For any escalation that reached L3 (orchestrator) or L4 (human), verify that L1 and L2 were genuinely attempted first.

| Escalation | L1 Attempted? | L2 Attempted? | Premature? |
|-----------|--------------|--------------|------------|
| | Yes / No | Yes / No | Yes / No |
| | Yes / No | Yes / No | Yes / No |

**Pass criteria:** All escalations show genuine prior attempts = ✅. Any premature escalation = ⚠️. Systematic skipping of the ladder = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

## Part 2: Output Quality Checks (10 points)

### 2.1 Content Pipeline Throughput

**Check:** Did the content pipeline produce the expected volume of output this week?

| Output Type | Expected | Actual | % Complete |
|-------------|---------|--------|------------|
| Articles/posts | | | % |
| Newsletter issues | | | % |
| Social posts | | | % |
| Research briefs | | | % |

**Pass criteria:** >90% of expected output delivered = ✅. 70-90% = ⚠️. Below 70% = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.2 Output Quality (Spot Check)

**Check:** Pull 3 randomly selected outputs from this week. Read them. Are they at acceptable quality?

| Output | Quality Rating (1-5) | Issues Found |
|--------|---------------------|-------------|
| | | |
| | | |
| | | |

**Pass criteria:** All 3 at 4+ quality = ✅. Any at 3 = ⚠️. Any at 1-2 = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.3 Metrics Reporting Accuracy

**Check:** Did all agents report only their owned metrics this week? Were any cross-agent metric conflicts identified?

Conflicts found: _______________________________________________

**Pass criteria:** No metric ownership violations = ✅. Any duplication or contradiction = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.4 Pipeline Handoffs

**Check:** Did work flow cleanly between agents this week? Were there any handoff failures (agent couldn't find expected input from upstream agent)?

| Handoff | Status | Issue (if any) |
|---------|--------|---------------|
| [Agent A] → [Agent B] | ✅ / ❌ | |
| [Agent B] → [Agent C] | ✅ / ❌ | |
| [Agent C] → output | ✅ / ❌ | |

**Pass criteria:** All handoffs clean = ✅. Any failed handoff = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.5 Revenue Pipeline Health

**Check:** Is the fleet's output connecting to business outcomes?

| Metric | This Week | Last Week | Trend |
|--------|----------|----------|-------|
| Newsletter subscribers | | | ↑ / → / ↓ |
| Content published | | | ↑ / → / ↓ |
| Revenue (owned by finance agent) | | | ↑ / → / ↓ |

**Pass criteria:** Flat or improving trend on key metrics = ✅. Declining on more than one = ⚠️.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.6 Agent Behavior Consistency

**Check:** Are agents behaving in accordance with their SOUL.md? Any out-of-character behavior observed?

Examples of out-of-character behavior: posting about things outside their scope, using wrong tone, operating in another agent's domain.

Observations: _______________________________________________
_______________________________________________

**Pass criteria:** No SOUL.md deviations observed = ✅. Notable deviation = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.7 Error Recovery Quality

**Check:** When agents encountered errors this week, were their recovery attempts intelligent (reading MEMORY.md, using known patterns) or naive (repeating the same failing approach)?

Evidence: _______________________________________________
_______________________________________________

**Pass criteria:** Agents showed pattern-matching on known errors = ✅. Agents made same mistakes as prior weeks = ❌ (MEMORY.md not being read or written).

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.8 Format and Destination Compliance

**Check:** Are outputs going to the right paths in the right formats? (No misdirected files, no wrong formats that broke downstream jobs)

Spot check 5 output files:

| File | Expected Path | Actual Path | Correct Format? |
|------|--------------|-------------|----------------|
| | | | Yes / No |
| | | | Yes / No |
| | | | Yes / No |
| | | | Yes / No |
| | | | Yes / No |

**Pass criteria:** All correct = ✅. Any wrong path or format = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.9 New Issues Identified This Week

**Check:** Did the fleet surface any new systematic issues that need to be addressed before they become recurring failures?

| Issue | Agent | Priority | Status |
|-------|-------|---------|--------|
| | | P0/P1/P2 | Open / Fixed |
| | | P0/P1/P2 | Open / Fixed |
| | | P0/P1/P2 | Open / Fixed |

**Pass criteria:** Issues found AND documented with fix plan = ✅. Issues found but no plan = ⚠️. Same issue appearing for third week in a row = ❌.

**Score: ✅ / ⚠️ / ❌ / —**

---

### 2.10 Operator Time Investment

**Check:** How much time did you personally spend managing the fleet this week (not including reviewing outputs you want to read — only time spent fixing problems, responding to alerts, intervening in stuck jobs)?

Time spent: _______ hours

**Pass criteria:**
- <1 hour: ✅ — Fleet is highly autonomous
- 1-3 hours: ⚠️ — Functional, some systematic issues to address
- 3-5 hours: ❌ — Fleet is not autonomous enough; identify biggest time sinks
- 5+ hours: ❌❌ — Fleet may be costing more time than it saves; escalate to full audit

**Score: ✅ / ⚠️ / ❌ / —**

---

## Weekly Scorecard Summary

| Check | Score |
|-------|-------|
| 1.1 Heartbeat health | |
| 1.2 Cron job success rate | |
| 1.3 Token/credential health | |
| 1.4 Escalation volume | |
| 1.5 Memory file currency | |
| 1.6 Data storage compliance | |
| 1.7 Cross-agent communication | |
| 1.8 Silence rule compliance | |
| 1.9 API cost trend | |
| 1.10 Self-heal effectiveness | |
| 2.1 Content pipeline throughput | |
| 2.2 Output quality | |
| 2.3 Metrics reporting accuracy | |
| 2.4 Pipeline handoffs | |
| 2.5 Revenue pipeline health | |
| 2.6 Agent behavior consistency | |
| 2.7 Error recovery quality | |
| 2.8 Format/destination compliance | |
| 2.9 New issues identified | |
| 2.10 Operator time investment | |

**Total ✅:** _______ **Total ⚠️:** _______ **Total ❌:** _______

---

## Overall Fleet Health Rating

- 18-20 ✅: **Excellent** — Fleet running autonomously and producing quality output
- 14-17 ✅: **Good** — Mostly healthy, 3-6 items to tighten up
- 10-13 ✅: **Fair** — Functional but significant gaps; prioritize ❌ items
- Below 10 ✅: **Needs Attention** — Fleet is not operating autonomously; do a full review

**This week's rating:** _______________________________________________

---

## Top 3 Actions for Next Week

Based on this scorecard, the three highest-priority improvements are:

1. _______________________________________________
2. _______________________________________________
3. _______________________________________________

---

*Agent Fleet Ops Playbook — BuildProven*
*buildproven.ai*
