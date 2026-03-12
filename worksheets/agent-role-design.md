# Worksheet: Agent Role Design

**Use this before you build a new agent.** Answer all 10 questions. If you can't answer a question, the agent isn't ready to build yet.

---

## The Agent You're Designing

**Agent name/ID:** _______________________________________________

**Date:** _______________________________________________

---

## Question 1: What Is This Agent's Core Purpose?

Write one sentence. Not a list — one sentence. If you need more than one sentence to describe the core purpose, the scope is too broad.

*The [agent name] agent's purpose is to:*

_______________________________________________
_______________________________________________

**Check:** Could you put this sentence in the agent's SOUL.md and have someone else understand exactly what this agent does? If not, tighten it.

---

## Question 2: What Work Comes IN to This Agent?

List every type of input this agent receives. For each input, specify: what type of content it is, where it comes from (which agent or system), and what format it's in.

| Input Type | Source (agent/system) | Format | Frequency |
|------------|----------------------|--------|-----------|
| | | | |
| | | | |
| | | | |
| | | | |

**Check:** Is every input either from a specific agent (via sessions_spawn) or from a specific file path? No input should be "from Discord" unless it's a direct human request.

---

## Question 3: What Work Goes OUT From This Agent?

List every type of output this agent produces. For each output, specify: what it is, where it goes (which agent or file path), and in what format.

| Output Type | Destination | File Path or Recipient | Format |
|-------------|-------------|----------------------|--------|
| | | | |
| | | | |
| | | | |
| | | | |

**Check:** Does every output have a specific, named destination? "Posts to social" is not specific enough. "Writes to /home/node/projects/content/queue/ready/" is specific.

---

## Question 4: What Is EXPLICITLY Out of Scope?

List at least 3 things this agent will NOT do, even though it technically could.

This is the conflict prevention question. Every capability you leave undefined will eventually get claimed or attempted.

1. This agent will NOT: _______________________________________________
2. This agent will NOT: _______________________________________________
3. This agent will NOT: _______________________________________________
4. This agent will NOT: _______________________________________________

**Check:** Do any of these "will not" items overlap with what an existing agent already does? If yes, you've confirmed there's no conflict. Document which agent owns it.

---

## Question 5: What Metrics Does This Agent Own?

List the specific numeric metrics this agent is responsible for tracking and reporting. Only list metrics this agent directly produces from its own work — not metrics it observes from other agents.

| Metric | What It Measures | How It's Calculated | Report Frequency |
|--------|-----------------|---------------------|-----------------|
| | | | |
| | | | |
| | | | |

**Check:** Is any metric on this list already owned by another agent? If yes, remove it from this list and note which agent owns it.

---

## Question 6: What Are the Escalation Paths?

When this agent hits a problem it can't solve, who does it escalate to?

**L1 (self-heal):** What does this agent try first? Second? Third?

1st attempt: _______________________________________________
2nd attempt: _______________________________________________
3rd attempt: _______________________________________________

**L2 (peer agent):** Which peer agent would be most useful for problems this agent can't solve?

Peer agent: _______________ For what types of problems? _______________________________________________

**L3 (orchestrator):** Under what conditions does this agent escalate to the orchestrator?

Escalate to orchestrator when: _______________________________________________

**L4 (human):** Under what conditions does this agent bring a problem to the human?

Bring to human only when: _______________________________________________

---

## Question 7: What Is This Agent's SOUL.md Personality?

An agent without a SOUL.md is an agent that will behave inconsistently. Describe the personality, communication style, and behavioral defaults for this agent.

**Tone:** _______________________________________________
(Examples: direct and technical, warm and informative, concise and data-focused)

**Communication defaults:**
- Posts to Discord: almost never / only for P0s / occasionally for high-value intel
- Default on completing a task: writes to file / notifies spawning agent / silent
- Writing style: _______________________________________________

**Absolute rules for this agent:**
1. _______________________________________________
2. _______________________________________________
3. _______________________________________________

---

## Question 8: What Are the Success Metrics for This Agent?

How will you know, at the end of each week, whether this agent did its job well?

| Success Criteria | How You Measure It | Target |
|-----------------|-------------------|--------|
| | | |
| | | |
| | | |

**The failure check:** If this agent ran all week and produced nothing useful, what would you have noticed and when?

Answer: _______________________________________________

If you can't answer this question, you don't have observability into whether this agent is working.

---

## Question 9: What Does the Heartbeat Check?

List what this agent's daily heartbeat should verify. Be specific.

**Authentication checks:**
- [ ] _______________________________________________
- [ ] _______________________________________________

**Data dependency checks:**
- [ ] _______________________________________________
- [ ] _______________________________________________

**Output pipeline checks:**
- [ ] _______________________________________________
- [ ] _______________________________________________

**Agent-specific checks:**
- [ ] _______________________________________________
- [ ] _______________________________________________

**The heartbeat passes when:** all of the above are green.
**The heartbeat fails when:** any of the above are red → specific alert to _______________________________________________

---

## Question 10: Conflict Prevention Check

Before you build this agent, verify there are no conflicts with the existing fleet.

**Overlap audit:**

| This agent does: | Does any existing agent already do this? | Which one? | Resolution |
|------------------|----------------------------------------|-----------|------------|
| | | | |
| | | | |
| | | | |

**Gap audit:**

Is there any work that currently falls between this agent and an existing agent? (Work that neither will clearly own?)

Work that might fall through: _______________________________________________
Which agent should own it? _______________________________________________

---

## Sign-Off

**I can answer all 10 questions clearly:** Yes / No

**No conflicts identified:** Yes / No (if No: list what still needs resolution)

**SOUL.md is drafted:** Yes / No

**Ready to build:** Yes / No

---

*Agent Fleet Ops Playbook — BuildProven*
*buildproven.ai*
