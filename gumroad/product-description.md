# Gumroad Product Listing: Agent Fleet Ops Playbook

## Headline
Agent Fleet Ops Playbook — Run Autonomous AI Agents That Actually Work

## Subheadline
25 pages of hard-won operational knowledge from running a 10-agent AI business fleet for 90+ days.

---

## Product Description (copy-paste to Gumroad)

---

You set up the agents. Now they're constantly breaking, posting noise, doing each other's jobs, or waiting for you to restart them.

That's not a problem with AI agents. That's a problem with how fleets are operated.

**Agent Fleet Ops Playbook** is a 25-page practical guide built from real production experience — running a 10-agent autonomous business fleet for 90+ days. Not a tutorial. Not a demo. The actual operational patterns, rules, and systems behind a fleet that runs 24/7 without constant human intervention.

---

### What's Inside

**PLAYBOOK.md** (the main 25-page guide)

**Chapter 1: Why Most AI Agent Setups Fail**
The five failure modes that hit almost every fleet builder — and exactly how to prevent each one. Agents posting noise. No self-healing. Metric conflicts. Lessons evaporating. No behavioral contracts.

**Chapter 2: Designing Your Fleet**
Start with 3 agents, not 10. The minimum viable trio (Orchestrator + Domain + Ops). When to add agents based on signals, not guesses. Role boundaries — the decision that prevents everything from breaking.

**Chapter 3: The Fleet Rules That Actually Matter**
The 12 rules from a real production fleet. Why `sessions_spawn` is the only way agents communicate. The silence rule. The self-heal ladder. Metric ownership. Memory discipline. Absolute paths — the unglamorous rule that breaks everything when ignored.

**Chapter 4: The HEARTBEAT System**
Proactive health monitoring before failures cascade. Why `HEARTBEAT_OK` is the most powerful output in fleet ops. What each agent checks. Silent heartbeats — how to get useful monitoring without Discord spam.

**Chapter 5: Handling Failures and Errors**
The self-heal ladder in concrete examples. Writing escalations that actually get resolved. Cron job error patterns and fixes. The tilde path trap. Token expiry patterns and recovery.

**Chapter 6: Building for Scale**
When to add memory (and when not to). Cross-agent data sharing patterns. Cron architecture for 70+ jobs. Model right-sizing: Haiku vs Sonnet vs Opus by task.

**Chapter 7: Making Your Fleet Actually Make Money**
Connect agents to business outputs. The content pipeline architecture. Measuring fleet ROI. What a healthy fleet looks like at 90 days.

**Appendix:** Quick reference (the 12 fleet rules), common failure modes and fixes, resources.

---

**Three Fillable Worksheets**

- **Agent Role Design** — 10 questions to define any new agent role before you build it. Prevents scope conflicts and unclear handoffs.
- **Automation Audit** — Rate every recurring task in your business across 6 domains. Triage what to automate first vs. leave to humans.
- **Fleet Health Scorecard** — 20-point weekly health check. 10 operational + 10 output quality. Know whether your fleet is actually autonomous or just expensive.

---

### Who This Is For

- Building an autonomous AI agent business on OpenClaw, Claude Code, or direct Anthropic API
- Already have at least one agent running but it requires too much of your time
- Want to scale from 1-2 agents to a functioning fleet without rebuilding from scratch
- Tired of agents that post constantly, conflict with each other, or stop working every few days

### Who This Is NOT For

- Complete beginners with no agents running yet (start with the [Agent Fleet Starter Kit](https://buildproven.gumroad.com/l/agent-fleet-starter-kit) instead)
- Looking for a framework overview rather than operational depth
- Enterprise teams with dedicated DevOps — this is for solo builders and small teams

---

### The Real-World Source

This playbook is extracted from a live operation: a 10-agent fleet running content production, research monitoring, social publishing, code deployments, ops monitoring, and financial tracking — autonomously — for a bootstrapped software business.

Every rule in the playbook exists because it was violated first and something broke. The tilde path rule? Someone's cron jobs were silently writing to the wrong directory for two days. The silence rule? The fleet was generating so much status noise that a real P0 alert got buried. The self-heal ladder? An agent was escalating token expiry errors to the human instead of refreshing them automatically.

This is operational knowledge from real production, not theory.

---

### Social Proof Hook

*"When it's working, you mostly don't hear from it. That silence is the success signal."*

The goal of this playbook is to help you build a fleet that earns that silence.

---

### Works With

Any Claude-powered agent setup including OpenClaw, Claude Code, and Anthropic API direct. Framework-agnostic patterns; examples drawn from OpenClaw.

---

### Pricing

**$27 standalone**

**$67 bundle** — Agent Fleet Ops Playbook + Agent Fleet Starter Kit (7 production-ready agent templates + SOUL.md frameworks + cron patterns). [See bundle →]

---

### Guarantee

If this doesn't give you at least 3 actionable changes you can make to your fleet this week, email brett@buildproven.ai for a full refund.

---

*Built by BuildProven — Where experienced professionals turn expertise into AI-built products.*

*Your expertise is the product. AI is just the factory.*

---

## Tags (for Gumroad discovery)
ai agents, autonomous agents, openai, claude, anthropic, ai fleet, agent ops, ai automation, claude code, openClaw, fleet management, agent operations, ai business

## Categories
- Software & Tools
- Business & Productivity
- AI / Machine Learning
