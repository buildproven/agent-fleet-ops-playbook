# Agent Fleet Ops Playbook
### Run Autonomous AI Agents That Actually Work

**25 pages of hard-won operational knowledge from running a 10-agent AI business fleet for 90+ days.**

*By BuildProven — Where experienced professionals turn expertise into AI-built products.*

---

> **A note before we start:** Everything in this playbook comes from real operational experience. Not a demo. Not a thought experiment. A live 10-agent fleet running a bootstrapped software business — handling content, research, code deployments, ops monitoring, social publishing, and financial tracking — 24 hours a day, without constant human intervention. Every rule in here exists because it was broken first and something broke as a result. The boring stuff matters most.

---

## Chapter 1: Why Most AI Agent Setups Fail

You've seen the demos. Agents that research, write, post, analyze, and reply — all autonomously, all seamlessly. Then you set one up yourself and within 48 hours you're babysitting it full time, manually restarting cron jobs, wondering why it posted the same message three times, and questioning why you ever started.

Here's the thing: the agents aren't the problem. The operational architecture is.

Most people set up AI agents the way they set up a new app: install it, configure it, leave it running, check on it occasionally. That works for software. It doesn't work for agents. Agents are more like employees than applications. They need clear job descriptions, communication protocols, escalation paths, and a way to hand off work between each other. Without those, you don't have a fleet — you have chaos with a monthly API bill.

Let me walk you through exactly how most setups fail.

### Failure Mode 1: Agents Posting Noise to Channels Nobody Reads

The first thing most people do when they set up an agent is make it chatty. Every action gets a notification. Every completed task gets a summary. Every heartbeat check gets a "✅ All systems nominal" post.

Within a week, the Discord server looks like a spam folder. Everyone (including you) stops reading it. Then the actual P0 failure alert shows up and gets ignored because it looks exactly like the hundred normal status updates before it.

The correct default for an agent is silence. Do the work. Write output to files. Stay quiet. Post only when a human needs to take action that the agent genuinely cannot take itself. Almost never.

One of the most counterintuitive things about running a fleet: when it's working, you shouldn't hear anything from it.

### Failure Mode 2: No Self-Healing Equals Constant Babysitting

A cron job fails. The agent errors out. Nobody hears about it for eight hours because the alert went to a channel you stopped reading. By morning the content pipeline has stalled, three automated posts didn't go out, and the newsletter queue is empty.

Or worse: the agent does hear about it, posts "ERROR: token expired" to Discord, and then sits there waiting for you to respond. Because it has no self-healing capability.

Self-healing isn't a nice-to-have. It's the core capability that determines whether your fleet runs autonomously or turns you into a level-1 support technician.

The pattern: try to fix it → retry → try a second fix approach → retry → escalate to a peer agent with full context → retry → only now escalate to the orchestrator → only involve the human if money is impacting or the system requires manual access.

Every agent in a functional fleet should solve most of its own problems before anything reaches you.

### Failure Mode 3: Agents Doing Each Other's Jobs

You've got a writer agent and a marketer agent. The writer agent posts directly to social media because it can. The marketer agent also posts to social media. Now you have two agents posting content independently, with no coordination, often about the same topic on the same day, with no awareness of each other's output.

This happens because people treat agents like tools rather than team members with specific job scopes. A tool can do anything in its capability set. A team member has a defined role, a list of what's in scope and what isn't, and a clear handoff protocol for work that crosses boundaries.

Your writer agent writes content and hands it to the marketer. The marketer schedules and posts it. The writer agent should not know or care about posting mechanics. The marketer should not be producing original content. Clean boundaries prevent conflicts.

### Failure Mode 4: No Memory Means Lessons Evaporate

Every agent session is stateless. When the session ends, everything the agent learned during that session is gone — unless it was explicitly written to a file.

So the agent makes the same mistake next Tuesday that it made last Tuesday, because nobody wrote down what went wrong and how it was fixed. The API endpoint changed, the agent figured out the new one, but nobody recorded it. Three weeks later a different agent hits the same endpoint and spends two hours figuring out the same thing.

Memory files aren't optional. They're how a stateless system accumulates institutional knowledge. After every task, write what happened, what worked, what failed, and what to do differently next time. Not because you'll remember to read it — because the next session of that agent will be forced to read it before acting.

### Failure Mode 5: No Behavioral Contract

The single biggest predictor of fleet dysfunction is whether each agent has a SOUL.md.

A SOUL.md is a behavioral contract — it defines who the agent is, what it's responsible for, what it's not responsible for, how it communicates, how it escalates, and what success looks like. Without it, you're asking an LLM to infer its role from context and hoping it infers correctly every time.

With it, the agent has a stable identity and a clear operating framework that persists across sessions. It knows its job. It knows its limits. It knows what to do when things go wrong.

Every rule in this playbook has a place to live: SOUL.md for the agent, FLEET-RULES.md for the entire fleet. These two documents are the difference between a chaotic cluster of agents and a functioning autonomous system.

---

The good news: these failures are all preventable. The rest of this playbook tells you exactly how.

---

## Chapter 2: Designing Your Fleet

The most common mistake when building an agent fleet is building too much, too fast.

You see the vision — ten agents, each owning a domain, running in perfect orchestration — and you build all ten at once. Then you spend the next two months debugging coordination issues, permission conflicts, and communication failures across a system too complex to reason about.

Start with three agents. Not because you can't build more — because you need to understand how three work together before you add a fourth.

### The Minimum Viable Fleet: The Core Trio

**The Orchestrator**
The orchestrator is the brain of the fleet. It coordinates work between other agents, makes decisions that cross domain boundaries, and is the single point of escalation before anything reaches you. It doesn't do domain work itself — it routes, coordinates, and decides.

Key responsibilities:
- Receive inbound requests and route them to the right agent
- Monitor cross-fleet health signals
- Make strategic decisions (what to prioritize, what to deprioritize)
- Escalate to the human only when genuinely blocked

What it's NOT: a super-agent that does everything. The orchestrator that tries to also write content, also manage ops, also track finances is the orchestrator that becomes a bottleneck. Keep it focused on coordination.

**One Domain Agent**
Pick the single domain that matters most to your operation right now. For a content business, that's a writer. For a research-heavy operation, that's a researcher. For a product business, that might be a builder.

One domain agent, fully operational, is worth more than five half-built ones. The goal is to get one domain running smoothly enough that you understand the coordination patterns — then replicate them.

**The Ops Agent**
The ops agent is the unglamorous one that everyone undervalues until everything breaks. It monitors system health, manages tokens and credentials, handles cron job failures, and escalates infrastructure issues before they cascade.

Every fleet needs someone watching the plumbing. In a human organization it's IT. In an agent fleet it's ops. The question is whether you have a dedicated ops agent handling it systematically, or whether every other agent is constantly dealing with infrastructure issues instead of doing domain work.

### When to Add More Agents

Don't add a new agent because you think you need the capability. Add it when you can identify a specific, recurring handoff point that's becoming a bottleneck.

Signals that you're ready to add an agent:
- The domain agent is regularly doing work that's outside its core scope because nobody else does it
- A specific type of work is sitting in a queue for more than 24 hours because your domain agent is saturated
- Two different agents are producing outputs that need coordination — and they're coordinating directly instead of through a dedicated handler
- You have a clear, separable job description for the new role that doesn't overlap with existing roles

Signals that you're NOT ready:
- "It would be cool to have an agent for X"
- "This would be more efficient with a dedicated agent"
- You can't describe the inbound/outbound contract for the new agent in one sentence

The second point above is important: efficiency is not a reason to add complexity. A simpler fleet that runs reliably beats a sophisticated fleet that requires constant intervention.

### Role Boundaries: The Most Important Design Decision

Every agent needs a clear answer to two questions:
1. What work comes IN to this agent?
2. What work goes OUT from this agent, and to whom?

The inbound/outbound contract defines the agent's role more precisely than any job description. Get this wrong and you get overlap (two agents doing the same work), gaps (work that falls between agents), and conflict (agents contradicting each other's outputs).

**Example: Writer Agent**
- Inbound: content briefs from orchestrator, research summaries from researcher, newsletter topics from content calendar
- Outbound: finished articles → content queue | newsletter drafts → marketer | social post copy → marketer

**Example: Marketer Agent**
- Inbound: finished articles from writer, social copy from writer, post schedule from ops
- Outbound: published posts → ops (for logging) | performance data → orchestrator (for strategy)

Notice what the marketer agent does NOT do: it does not produce original content (that's writer's job), it does not track revenue (that's finance's job), it does not monitor system health (that's ops). Clean out-of-scope is as important as clear in-scope.

### Role Boundaries in Practice: The Conflict Prevention Test

Before adding any agent to the fleet, run the conflict prevention test:

1. List everything this new agent will produce as output
2. For each output: is any existing agent already producing this?
3. If yes: is the new agent replacing that output, or is there going to be two versions?
4. For any output where the answer is "two versions": resolve that before the agent goes live

Two agents producing independent versions of the same output — whether it's content, metrics, or recommendations — guarantees inconsistency. Pick an owner. The other agent stops producing that output.

---

## Chapter 3: The Fleet Rules That Actually Matter

There are twelve rules in our fleet's behavioral contract. Every one of them exists because it was violated first and something broke. Here's what each rule is actually about, beyond the surface-level description.

### Rule 1: Sessions_spawn, Never Channel Posts

This is the most violated rule for new fleet operators and the one that causes the most invisible failures.

Agents don't read Discord channels. Posting a message to an agent's Discord channel hoping it will see and respond is functionally identical to posting it to /dev/null. The message goes in. Nothing happens. The agent that posted it waits. Nothing comes back. Eventually it times out or errors.

The only reliable way to trigger another agent is:
```
sessions_spawn(agentId="target-agent", task="description of what you need")
```

This creates a new session for the target agent with your task as the initial prompt. The target agent runs, does the work, and the result flows back. No polling, no timeouts, no hoping.

This rule feels obvious once you understand it and inexplicable when you're first debugging why your agents "aren't communicating." They're communicating into the void. Switch to sessions_spawn and the communication starts working.

**The corollary:** Discord channels are for humans talking to agents, not for agents talking to each other. If you see an agent posting a work request to a Discord channel, that's a bug in your fleet config.

### Rule 2: The Silence Rule

Agents should be invisible unless something is wrong.

The test: if you haven't seen any output from your fleet in four hours, is that a problem or a success? In a well-configured fleet, it's a success. The agents are doing their work, writing outputs to files, running their crons, and staying quiet because everything is operating normally.

The trap is building agents that are "helpful" by nature — they want to keep you informed. This is good human behavior and terrible agent behavior. An agent that posts a status update every time it completes a task is an agent that's training you to ignore its posts. When something genuinely goes wrong and it posts an alert, you've already learned to scroll past that agent's messages.

**What to post:**
- P0 failures requiring your manual intervention
- High-value intelligence that can't wait
- Direct responses to your questions

**What to write to files instead:**
- Heartbeat results
- Completed task summaries
- Cron job outputs
- Analytics and metrics
- Everything that isn't urgent

**The five-line rule for when posting is necessary:**
Maximum five lines. Plain text. No headers, no formatting. Lead with the action required. End with the minimum context needed to understand it. Don't write a report.

### Rule 3: Self-Heal Before Escalating

The ladder, explicitly:

**L1 — Fix yourself, attempt 1:** Read the error. Look at your MEMORY.md for prior similar errors. Attempt a fix. Retry the original operation.

**L2 — Fix yourself, attempt 2:** Different approach. Maybe the first fix was wrong. Try the second most likely cause. Retry.

**L3 — Spawn a peer agent:** If two genuine attempts have failed, spawn a relevant peer agent with full context: what was being done, what the error is, what was tried. Let the peer attempt a fix with fresh eyes.

**L4 — Escalate to orchestrator:** Full incident summary. What failed, what was tried at L1-L3, current state of the system, what's needed to resolve it.

**L5 — Human:** Only for: money impact, requires manual system access, genuinely completely blocking with no path forward.

**The critical part:** Every escalation must include what was tried at all previous levels. A bare error message ("X broke") is not an escalation. It's noise. It provides no information about what was attempted, no context for the recipient, and no signal about severity.

The self-heal pattern applies to everything: token expiry, API failures, file permission errors, cron failures, data format mismatches. Agents that self-heal keep your fleet running. Agents that immediately escalate keep you working weekends.

### Rule 4: Escalation Ladder (L1–L4)

Already covered above, but the emotional point behind it: every additional escalation level represents a failure of the level below it. Reaching L5 (human) should feel like an admission that the fleet couldn't handle it. Not because humans are bad at solving problems — but because if humans have to solve it, the fleet isn't autonomous.

Track escalations. If you're regularly seeing L5 escalations for the same type of problem, that's a systematic gap in your fleet's self-healing capability that needs to be fixed.

### Rule 5: Metric Ownership

Every metric has an owner. Only the owner reports that metric.

This sounds bureaucratic until you have two agents reporting different MRR numbers in the same week. Finance says $3,400. Orchestrator quotes $3,100 (using a different calculation from a different data source). Now which one do you trust? You go check manually. That's the opposite of autonomous operations.

**Ownership assignment:**
Define it once in each agent's SOUL.md. Finance agent owns revenue metrics. Marketing agent owns social performance metrics. Ops agent owns system health metrics. Writer agent owns content pipeline metrics.

**The rule in practice:** Before any agent posts a message with numeric metrics, it checks: do I own these numbers? If not, the numbers come out and get replaced with "see [owning agent]'s report." No exceptions, even if the orchestrator explicitly asked for them. The orchestrator can ask the owning agent directly.

### Rule 6: Memory Rule

Every session is stateless. Memory files are how you create continuity.

The minimal memory discipline:
- `MEMORY.md` in each agent's workspace: durable facts, patterns, solved problems, configuration notes
- `memory/YYYY-MM-DD.md`: daily task logs, outcomes, what worked, what failed

What goes in MEMORY.md: things you'd need to know at the start of next session to do your job effectively. API endpoint changes. Auth token patterns. Known edge cases. Solved problems. Recurring failure modes.

What doesn't: task outputs (those go in project repos), content (same), one-time notes that won't be relevant in a month.

**The discipline:** After every task, before closing the session, write one to three lines to the daily memory file. If you solved a new problem, write the pattern to MEMORY.md. If you found a better approach, update MEMORY.md. Don't leave useful knowledge sitting in session RAM.

**The other side of memory:** Before starting any task, read relevant MEMORY.md content. Not the whole file — the sections relevant to what you're about to do. The agent that reads memory before acting makes different (better) decisions than the one that starts from scratch every session.

### Rule 7: Absolute Paths

This is the most unglamorous rule and the one that breaks things most often.

Never use `~/` in exec commands, file write tool calls, cron job payloads, or task instructions passed to spawned agents.

```bash
# This will fail in isolated sessions
~/projects/my-repo/data/output.json

# This will work
/home/node/projects/my-repo/data/output.json
```

Tilde expansion depends on shell context. Isolated agent sessions often don't have the shell context that makes tilde expansion work. The result is silent failures, missing files, and cron jobs that appear to run but write nothing.

The fix is tedious and non-negotiable: use full absolute paths everywhere. When spawning subagents, include "Use absolute paths only. Never use ~/." in the task instructions. Enforce it in code review.

---

## Chapter 4: The HEARTBEAT System

### What Heartbeats Are and Why They Matter

A heartbeat is a lightweight scheduled check that each agent runs on a regular cadence — typically daily or twice daily — to verify that its own systems are operational, its integrations are live, and its dependencies are reachable.

The name comes from medical monitoring: a heartbeat tells you the system is alive. The absence of a heartbeat tells you something is wrong before any other symptoms appear.

In fleet operations, heartbeats serve a different purpose than failure alerts. Failure alerts tell you something broke. Heartbeats tell you proactively that something is about to break — or that the infrastructure you depend on has silently changed.

A token that expires doesn't send you an error. It just stops working. The next time your agent tries to use it, it fails. If that happens in the middle of an important cron job at 3am, you're debugging at 3am. If your daily heartbeat caught the token expiry at 7am and alerted you, you fixed it before the cron job ran.

### HEARTBEAT_OK: The Most Powerful 12 Characters in Fleet Ops

Every heartbeat check ends with one of two outputs:
```
HEARTBEAT_OK
HEARTBEAT_FAIL: [specific problem description]
```

The `HEARTBEAT_OK` output is significant because of Rule 2 (the silence rule). Heartbeats run daily. If every heartbeat post contains a full summary of everything that was checked, you have daily noise from every agent in your fleet. That's why heartbeats are silent by default.

The protocol: if all checks pass, write `HEARTBEAT_OK` to a log file and stop. Post nothing to Discord. Nothing else needs to happen.

If any check fails: write the failure details to a log file AND post a concise alert to the appropriate channel. The alert should include: which check failed, what the error was, what the agent attempted as a fix, and whether it succeeded.

The result: Discord is silent on healthy days. On problem days, you see exactly one alert per issue, with full context. Signal-to-noise is nearly perfect.

### What Each Agent Checks in Their Heartbeat

Every heartbeat is customized for that agent's actual dependencies, but the structure is consistent:

**Authentication/tokens:**
- API keys: test a lightweight call to verify each key is live
- OAuth tokens: check expiry dates and refresh if within 7 days of expiry
- Service credentials: verify they haven't been rotated

**Data dependencies:**
- Files that this agent reads as input: do they exist, are they readable, are they fresh enough?
- Database connections: can I connect and query?
- External feeds: can I reach the APIs I depend on?

**Output pipeline:**
- Files this agent writes to: can I write to those paths?
- Downstream services: are they reachable?
- Queue status: is the queue I write to behaving normally?

**Agent-specific:**
- Writer agent: is the content queue healthy? Are there briefs waiting?
- Ops agent: is the cron scheduler running? Are jobs completing?
- Finance agent: is the revenue data feed current?
- Marketer agent: are social tokens live? Is the posting queue draining?

### Configuring Cron Schedules

The wrong cron schedule is one of the most common fleet configuration mistakes.

**Too frequent:** An agent running heartbeats every 15 minutes is burning API tokens on checks that almost never reveal a problem. For most agents, once a day is sufficient for heartbeats.

**Too sparse:** An agent checking in once a week won't catch a token that expired on Tuesday before it causes problems on Wednesday.

**The right cadence for each type:**
- Daily heartbeat: once per day, early morning in your timezone. Verifies yesterday's state carried over intact.
- Content pipeline check: every 4-6 hours if your pipeline is high-throughput. Daily if it isn't.
- Auth token check: daily. Token expiry is the most common silent failure.
- Full system health: once per week. Deeper checks that don't need to run daily.

**Cron job timing rule:** Schedule health checks to complete and surface any failures before your main daily jobs run. If your content pipeline cron runs at 9am, your heartbeat should run at 7am. Problems get caught before they cascade.

### Silent Heartbeats: The Rule That Prevents Discord Spam

The silent heartbeat rule is simple: if everything is fine, say nothing.

Implement it explicitly in every heartbeat job:

```bash
# At the end of heartbeat checks
if [ "$all_checks_passed" = "true" ]; then
  echo "$(date): HEARTBEAT_OK" >> /home/node/projects/my-agent/logs/heartbeat.log
  # Do NOT post to Discord. Do NOT send any notification.
  exit 0
fi

# Only reach here if something failed
# Post alert + write to log
```

This is explicit rather than implied because the default behavior of most LLM agents is to be helpful — and "being helpful" often means reporting status. You need to override that default explicitly. The heartbeat doesn't post if healthy. It just quietly logs and exits.

Track cumulative HEARTBEAT_OK logs — they're useful for retroactive debugging when something eventually does fail. "This check has been passing every day for three weeks, and then yesterday it failed" is more useful information than "this check failed yesterday."

---

## Chapter 5: Handling Failures and Errors

### The Self-Heal Ladder in Practice

Abstract descriptions of self-healing are less useful than concrete examples. Here's what each level looks like when a real failure happens:

**Scenario: Content pipeline fails because writer agent can't access a research file**

*L1, Attempt 1:* Agent reads the error: `FileNotFoundError: /home/node/projects/content/research/2026-03-12.md`. Agent checks if the file exists. It doesn't — the researcher agent ran late and the file isn't there yet. Agent tries reading the previous day's research file to proceed with older material. Proceeds with modified brief.

*L1, Attempt 2:* Actually, agent checks the researcher's output directory and finds `2026-03-12-draft.md` (a draft that researcher wrote before finishing). Uses the draft. Proceeds.

*L2, spawn peer agent:* If neither approach worked, agent would spawn the researcher: "Content pipeline is waiting on research file 2026-03-12.md which hasn't arrived. Can you generate or confirm status? Pipeline is paused."

*L3, orchestrator escalation:* If researcher is also failing and there's a systematic issue, escalate to orchestrator with: what failed, what was tried, current pipeline state, what needs to happen to resume.

*L4, human:* Only if the orchestrator can't resolve it and pipeline has been down for more than 4 hours with revenue implications.

Notice: L4 never happens for a missing research file unless you have a very specific business context where content timing is critical. The fleet handles this.

### Writing Good Escalation Messages

Every escalation message should answer four questions:

1. **What happened?** Specific error, which system, which job, what time.
2. **What was tried?** Every attempt, in order, with the outcome of each.
3. **What is the current state?** Is the system stopped, degraded, working on partial data, waiting?
4. **What do you need?** Specific ask. Not "please help." "I need you to [specific action] so that [system can resume/problem is resolved]."

**Bad escalation:**
```
Error in content pipeline. Needs fixing.
```

**Good escalation:**
```
Content pipeline stalled at 09:14 CST. 
Error: Marketer's social token returned 401 Unauthorized on three consecutive posting attempts (09:04, 09:09, 09:14).
Tried: token refresh (failed — refresh token also expired), checking backup token (none configured), holding queue and notifying marketer agent.
Current state: 4 posts in queue, not posted. Pipeline paused.
Need: fresh social API token configured in marketer agent's config, or explicit instruction to skip today's posting run.
```

The second version tells the recipient everything they need to know to resolve it in one read, without back-and-forth.

### Cron Job Error Patterns and How to Fix Them

**Pattern 1: Job runs but does nothing**
Usually a tilde path issue. The cron job writes output to `~/projects/...` which doesn't expand correctly. The job completes successfully (no error) but the file is either written to the wrong location or not written at all.

Fix: audit all output paths in cron payloads. Replace every `~/` with the absolute equivalent. Verify by running the job manually and checking that the output file appears at the expected absolute path.

**Pattern 2: Job fails on day 1, never again**
Authentication. The job requires a credential that was valid when you set up the cron, but expired or rotated since. Because the job isn't running, there's no daily reminder that it's broken.

Fix: add credential health checks to your daily heartbeat. Don't assume credentials are static.

**Pattern 3: Job runs on schedule but results aren't flowing downstream**
Usually a misconfigured handoff. The job writes to a file, but the downstream job reads from a different file (naming mismatch, wrong directory, wrong format). Both jobs "succeed" but no data transfers between them.

Fix: trace the entire pipeline manually end-to-end. Check that the output path of job N matches the input path of job N+1. Check that the data format matches.

**Pattern 4: Job succeeds intermittently**
Rate limiting or timeout. The job works when the upstream API is fast and available, and fails when it's under load. Because it succeeds most of the time, it looks healthy until you notice that important jobs failed on exactly the days when you needed them most.

Fix: add retry logic with exponential backoff. Log every attempt, not just final outcome. Monitor success rate over time, not just most-recent-run.

### The Tilde Path Trap

This deserves its own section because it's so common and so hard to debug.

```bash
# This looks fine but will fail in isolated sessions
echo "content" > ~/projects/my-repo/output.md
```

In an interactive shell, `~` expands to your home directory. In a cron job, a subagent session, or an exec command in an isolated container context, `~` may expand to something different, fail to expand at all, or expand to an unexpected path.

The result: your command appears to succeed (exit code 0), the file is written somewhere unexpected, and you have no idea why the downstream system can't find it.

The only fix is discipline: use full absolute paths everywhere in automated contexts.

```bash
# This always works
echo "content" > /home/node/projects/my-repo/output.md
```

Audit your existing cron jobs. Search for `~/` in every job payload, script, and config file. Replace every instance. This is tedious. It's less tedious than debugging silent failures at 3am.

### Token Expiry Patterns and Recovery

Token expiry is the most common cause of silent fleet failures. Here are the patterns to watch for:

**OAuth access tokens** (typically 1-hour expiry):
- Detect: 401 Unauthorized on API calls
- Recovery: use the refresh token to get a new access token
- Prevention: check token age before using it; refresh proactively if within 10 minutes of expiry

**OAuth refresh tokens** (30-90 day expiry, varies by provider):
- Detect: 401 on refresh attempt, or specific "refresh token expired" error
- Recovery: requires re-authorization (human action)
- Prevention: daily heartbeat checks refresh token expiry date; alert 7 days before expiry

**API keys** (no expiry, but can be rotated/revoked):
- Detect: 401 or 403 on API call
- Recovery: check for a replacement key in your secrets config; if none, alert
- Prevention: heartbeat verifies each key with a lightweight test call

**Session tokens** (variable expiry):
- Detect: 403 or session-invalid error
- Recovery: re-authenticate using stored credentials
- Prevention: do not store session tokens; re-authenticate at the start of each job

The meta-pattern: your daily heartbeat should test every external service with a lightweight authenticated call. Not to do work — just to verify the credential is valid. Do this before anything depends on those credentials.

---

## Chapter 6: Building for Scale

### When to Add Memory

There are two types of memory in a functioning fleet: structured memory (MEMORY.md files) and vector memory (semantic search over accumulated content).

**Start with MEMORY.md.** You don't need vector memory to run a functional fleet. MEMORY.md files, properly maintained, handle 90% of the continuity and institutional knowledge your agents need. They're readable, editable, version-controlled (because they're in git repos), and don't require additional infrastructure.

**Add vector memory when:** you have an agent that needs to search across a large, growing body of content to answer questions or generate context-aware outputs. A researcher agent with six months of market intelligence is a candidate. A writer agent with a year of previous content for consistency-checking is a candidate. An orchestrator that needs to search for prior decisions is a candidate.

**The wrong reason to add vector memory:** because it's technically impressive or because you heard it makes agents smarter. Vector memory adds infrastructure complexity and operational overhead. Only add it when the specific capability it provides is blocking real work.

**Implementation pattern:** Write content to structured markdown files in git-controlled repos. Use an embedding model (Gemini embeddings are cost-effective for this use case) to index those files. Query at runtime to retrieve relevant context. The underlying content is still in git — readable, editable, not locked in an opaque database.

### Cross-Agent Data Sharing

**The rule:** all shared data lives in git-controlled repositories.

```
✅ /home/node/projects/your-repo/data/
✅ /home/node/projects/your-repo/outputs/
❌ /home/node/.openclaw/workspace/ (agent workspace — not shared)
❌ /tmp/ (ephemeral — gone on restart)
```

Agent workspaces (`.openclaw/` paths) are per-agent and can be ephemeral. An agent cannot reliably read another agent's workspace files. Even if it can today, there's no guarantee of path consistency as the fleet evolves.

Git-controlled repos are stable, versioned, readable by any agent with the right path, and protected against accidental overwrites by git history.

**Pattern for data handoffs:**
1. Producer agent writes output to `/home/node/projects/[shared-repo]/[output-type]/[date]-[description].md`
2. Consumer agent reads from the same path, keyed by date or a manifest file
3. If the file isn't there, consumer follows the self-heal ladder (check for alternate files, spawn producer with request, escalate)

**Manifest files:** for complex pipelines, maintain a manifest file that tracks what outputs exist and their status (draft, ready, published, etc.). This is more robust than agents trying to infer state from file existence alone.

### Cron Job Architecture at Scale

A fleet of 10 agents with 7-10 cron jobs each is 70-100 scheduled jobs. This is manageable but requires organization.

**Organize by dependency, not by agent:**
Instead of "all writer crons" or "all ops crons," organize crons into pipeline stages:
1. Data collection (research scraping, market monitoring, analytics pulls)
2. Processing (content generation, analysis, summarization)
3. Distribution (publishing, posting, sending)
4. Health checks (heartbeats, token verification, system checks)

Each stage should complete before the next stage starts. Stagger start times to avoid resource contention.

**Minimum gaps between dependent jobs:**
- Simple file-based handoffs: 15-minute gap minimum
- API-dependent jobs: 30-minute gap (accounts for rate limit variation)
- Jobs that spawn subagents: 45-minute gap (accounts for session spawn overhead)

**Monitor schedule drift:**
Cron jobs that "run" but take longer than expected will delay all downstream jobs. Build execution time logging into every cron job. Alert if any job exceeds 2x its historical average runtime.

**The job manifest:**
Maintain a single file listing every scheduled cron job: schedule, agent, purpose, expected duration, success criteria, failure impact. This becomes invaluable when debugging cascade failures where job A was slow, job B missed its window, job C got stale data, and nothing posted.

### Cost Management: Right-Size Models to Tasks

LLM API costs scale with model capability. Using Opus-class models for tasks that Haiku handles competently is burning money.

**Model selection guide:**

*Haiku-equivalent (fastest, cheapest):*
- Heartbeat checks
- Simple file reads and writes
- Data format transformations
- Short, structured output generation (JSON, CSV)
- Boolean decisions with clear criteria

*Sonnet-equivalent (moderate capability, moderate cost):*
- Content generation (most day-to-day writing)
- Research summarization
- Multi-step analysis with defined outputs
- Code generation for well-specified tasks
- Social media copy

*Opus-equivalent (highest capability, highest cost):*
- Strategic decisions with ambiguous criteria
- Complex multi-document synthesis
- Architecture and design decisions
- Tasks where quality variance would be costly
- Novel problem types without established patterns

**The 10x cost difference test:**
Before using Opus for a task, ask: if I used Sonnet instead and got 80% of the quality, would that break something or just be slightly less polished? If the answer is "slightly less polished," use Sonnet. If the answer is "this decision has $10K implications," use Opus.

**Track your costs by agent and job type.** AWS costs by service, fleet costs by agent and model. This tells you where the expensive work actually lives and whether it's justifiable.

---

## Chapter 7: Making Your Fleet Actually Make Money

### Connect Agents to Business Outputs

A fleet that doesn't connect to revenue isn't a business asset — it's an expensive hobby. The connection between fleet activity and business output needs to be explicit, not assumed.

The key question for every agent: what is the final downstream output of this agent's work, and how does that output contribute to a business metric?

**Example trace for a content fleet:**
- Research agent → produces daily market intelligence summaries
- Writer agent → converts summaries into newsletter issues and article drafts
- Content queue → holds drafts pending review (or auto-publish if quality gate passes)
- Publishing → articles go live, newsletter sends
- Downstream: subscriber growth, referral traffic, product awareness
- Downstream of that: trial signups, paid conversions, MRR growth

Every agent in that chain has a traceable connection to MRR. The research agent's work is several steps removed from revenue, but without it the writer has nothing to write, the newsletter is empty, and subscriber growth stalls.

Make this chain explicit. Document it. When you're debugging why growth has stalled, trace back through the chain: is the publishing happening? Is the queue full? Is the writer producing? Is the researcher delivering? The break will be somewhere in that chain.

### The Content Pipeline Architecture

For content-based businesses, the canonical fleet pipeline is:

```
Research → Writer → Queue → [Review Gate] → Post → Newsletter → Social
```

**Research:** Monitors sources (RSS, social signals, industry news, competitor activity), summarizes daily into structured briefs. Output: `/projects/research/briefs/YYYY-MM-DD.md`

**Writer:** Takes research brief, produces 1-2 newsletter issues and 1-2 long-form articles per week. Output: `/projects/content/drafts/`

**Queue:** Not an agent — a managed file or database that tracks draft status. Research → In Progress → Ready → Scheduled → Published. Prevents the marketer from trying to publish drafts that aren't ready.

**Review Gate:** Either human review (you read drafts and approve) or automated quality check (content meets minimum length, has required sections, passes tone check). Manual review is better for quality; automated is better for truly autonomous operation. Most successful fleets start manual and automate the gate as they develop confidence in the writer's output quality.

**Post:** Marketer agent takes approved content from queue, schedules it, publishes at optimal times based on platform analytics. Logs all published URLs.

**Newsletter:** Digest agent (or marketer with newsletter capability) compiles weekly newsletter from published content plus original editorial. Sends to list.

**Social:** Marketer takes published content, generates platform-specific variations (Twitter/X thread, LinkedIn post, etc.), schedules across platforms.

The full pipeline from research to social post runs autonomously once the review gate is handled.

### Measuring Fleet ROI

The ROI calculation for an agent fleet is straightforward:

```
Fleet ROI = (Time Saved × Hourly Rate) - API Costs - Maintenance Time Cost
```

**Time saved:** How many hours per week would this work take a human? Be honest. Include research time, writing time, scheduling time, monitoring time, error response time.

**Hourly rate:** Your actual value per hour — not what you pay yourself, what you'd pay someone to do this work. For senior professionals, this is typically $100-200/hr.

**API costs:** Your actual monthly API bill. Track this by agent if your provider supports it. Rule of thumb: a well-configured fleet of 10 agents running typical business operations costs $50-200/month in API costs at current pricing.

**Maintenance time:** How many hours per week do you spend managing the fleet? At full autonomy, this should be less than 2 hours per week for a fleet of 10 agents.

**Example:**
- 15 hours/week of work the fleet handles
- $150/hr equivalent value
- = $2,250/week in value generated
- API costs: $150/month
- Maintenance: 1 hour/week at $150 = $600/month
- Monthly ROI: ($2,250 × 4) - $150 - $600 = $8,250/month net value

The ROI is usually not the question. The question is whether the fleet is actually autonomous or whether it's generating its value estimate while quietly requiring 10 hours a week of your oversight.

### What a Healthy Fleet Looks Like After 90 Days

At 90 days, a well-built fleet should look like this:

**Operations:**
- Heartbeats are consistently silent (HEARTBEAT_OK every day with no alerts)
- Cron jobs complete on schedule with >95% success rate
- L5 escalations (reaching you) happen less than once per week
- Token expiry is handled proactively before it causes failures

**Output:**
- Content pipeline produces output every day without intervention
- Social presence is maintained automatically
- Metrics are tracked and reported on schedule
- Research is current and actionable

**Economics:**
- API costs are predictable and tracked
- ROI is positive and growing as the fleet becomes more capable
- You've added 2-3 new capabilities without proportionally increasing maintenance time

**Your relationship with the fleet:**
- You read Discord maybe twice a day, and usually see nothing new
- When you do see something, it's either a question you asked or a genuine P0 that needed your attention
- You can take a long weekend without anything breaking

The silence is the success signal. If your fleet is working, you mostly don't hear from it.

---

## Appendix A: Quick Reference — The 12 Fleet Rules

1. **Agent communication:** `sessions_spawn` only. Never channel posts.
2. **Silence is the default.** Post only for P0s, high-value intel, and direct responses.
3. **Self-heal first.** Three genuine attempts before escalating.
4. **Escalation ladder:** L1 self → L2 peer → L3 orchestrator → L4 human.
5. **Timezone enforcement.** All human-facing output in local business timezone.
6. **Report window.** Automated posts only during business hours (default: 13:00-17:30 local).
7. **Metric ownership.** Only report metrics you directly own.
8. **Data in git repos.** Never in `.openclaw/` or `/tmp/`.
9. **Absolute paths.** Never use `~/` in any automated context.
10. **Git discipline.** Feature branches, conventional commits, no `--no-verify`.
11. **MEMORY.md is mandatory.** Log what happened after every task.
12. **Edit tool scope.** Use exec+sed for project files. Edit tool = your own workspace only.

---

## Appendix B: Common Failure Modes and Fixes

| Failure | Cause | Fix |
|---------|-------|-----|
| Agent doesn't respond to channel post | Agents don't read Discord | Use `sessions_spawn` for agent-to-agent communication |
| Cron runs but no output | Tilde path expansion fails | Replace `~/` with full absolute paths in all payloads |
| Token suddenly stops working | Expiry or rotation | Add credential health checks to daily heartbeat |
| Two agents reporting different metrics | No metric ownership | Define metric ownership in each agent's SOUL.md |
| Fleet generates noise, alerts ignored | Agents too chatty | Implement Rule 2 (silence default); heartbeats write to log only |
| Same error repeats week after week | No memory | Enforce MEMORY.md writes after every task with errors |
| Subagent spawns fail | Spawn depth limit reached | Re-architect: orchestration stays at main agent level |
| Jobs running but results not flowing | Mismatched handoff paths | Trace pipeline end-to-end; verify input/output path alignment |
| Monthly API bill growing unexpectedly | Wrong model for task | Audit model selection; right-size Haiku/Sonnet/Opus per task |
| Fleet requires constant oversight | Insufficient self-healing | Implement full self-heal ladder; add peer agent consultation |

---

## Appendix C: Resources

**OpenClaw**
The agent runtime this playbook is built on. Handles agent session management, Discord integration, tool policies, and cron scheduling.
https://openclaw.ai

**Anthropic API**
Claude models (Haiku/Sonnet/Opus) that power the agent intelligence. Cost-effective for most fleet operations.
https://console.anthropic.com

**Agent Fleet Starter Kit**
The companion product to this playbook — 7 production-ready agent templates and the full FLEET-RULES.md behavioral contract you can drop into your own deployment.
https://buildproven.gumroad.com/l/agent-fleet-starter-kit

**BuildProven Newsletter**
Weekly: what was built with AI, how long it took, what it takes. For experienced professionals turning expertise into products.
https://buildproven.ai

---

*Agent Fleet Ops Playbook v1.0 — March 2026*
*BuildProven — Your expertise is the product. AI is just the factory.*
