---
title: Defender Agentic SOC - Autonomous AI Agents with a Runtime-Agnostic MCP and Postgres Ledger
author: pit
date: 2026-12-13
last_modified_at: 2026-12-17
categories: [blogging, poc]
tags: [ai-agents, defender, threat-hunting, mcp, microsoft-foundry, azure-functions, postgresql, agent-memory, agentic-soc, a2a]
render_with_liquid: false
---

Most Defender investigations follow the same rhythm: take an identifier, pivot through tables and APIs, enrich what you find, and write down a verdict. Giving an agent those tools is the easy part. The harder questions show up later: several agents investigate at once, a model request hits its token limit halfway through, or an agent wants to write something to an incident it should not touch.

That is what I built this sample around. **Microsoft Foundry runs the agents, an Azure Functions MCP owns the tools and their controls, and PostgreSQL keeps the state that should survive a model invocation.**

The agents work around the clock without anyone opening a chat. Changed incidents, scheduled hunts, inventory jobs, and threat campaigns start them, and they all share the same tools, memory, and report archive. My goals: 

- autonomous first
- cheap to run
- easy to maintain
- easy to extend with one more focused agent
- agent runtime agnostic
- central mcp and shared ledger

![Your SOC, your agents: incident changes, scheduled hunts, inventory jobs, threat campaigns, and a Perception design idea start specialized agents that share one Defender MCP, a PostgreSQL ledger, and a Blob report archive](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/defender-agentic-soc-principles.svg)
_The whole picture on one page: what starts the work, which agents pick it up, and the shared backbone. Dashed boxes are design ideas, not built._

> **Sample and status:** the [Defender Agentic SOC repository](https://github.com/pisinger/defender-agentic-soc) contains the infrastructure, Function code, agent instructions, and deployment scripts. This post reflects the source as of December 17, 2026. It is a lab sample, not a production deployment.
{: .prompt-info}

## 🧩 The Architecture at a Glance

![Foundry agents share one Defender MCP on Azure Functions; a Jobs dispatcher with Storage queue and PostgreSQL ledger starts runs; optional Logic Apps start agents or act as HITL tools](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/architecture.svg)

| Component | Responsibility |
|---|---|
| Foundry agents | Investigation reasoning, A2A delegation, a readable report plus one structured JSON block per run |
| MCP Function App | Defender evidence, hunting queries, memory, validation, caching, guarded writes |
| Jobs Function App | The dispatcher: incident queue, scheduled hunts, follow-ups, tenant refreshes, agent timers |
| PostgreSQL | Checkpoints, tool-step records, entity history, tenant context, CVE snapshots, campaign query memory, run ledger |
| Blob storage | Full Markdown report per agent run, kept for 90 days |
| Optional Logic Apps | Incident-triggered or manual starts; human-approval flows as a future pattern |

The two Function Apps share one code package but have separate managed identities. Agents never talk to PostgreSQL directly; they only see MCP tools. That one rule keeps the database schema an implementation detail I can change without touching 25 sets of instructions.

> **Agent runtime agnostic by design.** The core of this sample is the Defender MCP and its PostgreSQL state, not the agent runtime. Evidence shaping, caching, memory, run ledger, budgets, and write gates all live behind the MCP, so Foundry agents, the Copilot harness, or another MCP-capable host use the same tools and share the same state. Foundry is where I run the agents today; it is not where the logic lives.
{: .prompt-tip}

![Repository tree: agents, docs, Jobs functions, Bicep infrastructure, the Defender MCP server, hunting queries, scripts, tools and GitHub workflows, with the purpose of each folder](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/repo-structure.svg)
_Where things live in the repository: one folder per agent, one MCP, query sources by domain, and Bicep modules per area._

## 🧭 Why My Own MCP, and Why Foundry

I used Sentinel's data exploration MCP a lot. It was easy to bring in, because Copilot and Foundry offered it as a ready-made connector. The recurring problem in my customer work was adoption: many tenants I worked with had not onboarded to the Sentinel data lake. Microsoft also has a Defender triage MCP, but when I started there was no equivalent native connector or tool for it in Copilot and Foundry, so for Defender data I ended up building my own MCP anyway. I also wanted control over three things a generic connector does not give me: how evidence is shaped before the model sees it, shared memory across agents, and very narrow write permissions. Owning the MCP gives me that, starting with the Defender data a tenant already has.

Foundry is where I prefer to run the agents. I can iterate on instructions in the playground, follow tool calls in the trace view, and version every agent. Each agent also gets its own [Microsoft Entra agent identity](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#agent-identity-and-endpoint), which I would otherwise have to build myself.

![Foundry agent list with the incident orchestrator, its specialists, the hunting orchestrator, the hunters, and the standalone agents](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/foundry-agent-roster.png)
_The roster in Foundry: 25 agents, each with its own version and Microsoft Entra agent identity._

![Foundry project monitoring with agent runs, token usage, errors, and model duration across the agents](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/foundry-project-monitoring.png)
_Foundry project monitoring in my lab on November 29, 2026: runs, token usage, errors, and model duration per agent. Some agent names are older names or test agents from that day._

![Foundry trace list with one trace ID per agent run, status, duration, and token counts](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/foundry-agent-runs-and-their-trace-ids.png)
_The trace view: one trace ID per Agent Framework run, which is what my run ledger keys on._

That identity also shows up in Defender XDR. I can take the project's agents from `AgentsInfo` and find multi-agent traces in `CloudAppEvents`, which is handy for following an orchestrator and its A2A calls:

```kql
// Multi-agent traces: one TraceId touched by more than one ps-* agent
let projectAgents = AgentsInfo
| where Timestamp > ago(30d)
| where SourceAgentId has "/projects/<project-name>/" and Name startswith "ps-"
| distinct EntraAgentID;
CloudAppEvents
| where Timestamp > ago(30d)
| extend AgentName = tostring(RawEventData.AgentName)
| where AgentName startswith "ps-" and tostring(RawEventData.AgentId) in (projectAgents)
| extend TraceId = coalesce(tostring(RawEventData.TraceId), tostring(RawEventData.CopilotEventData.TraceId))
| where isnotempty(TraceId)
| summarize Agents = make_set(AgentName), AgentCount = dcount(AgentName), Start = min(Timestamp) by TraceId
| where AgentCount > 1
| order by AgentCount desc
```

The trace ID leads to the matching run in Foundry and in the MCP ledger.

> Replace `<project-name>` with your Foundry project and confirm `AgentsInfo` and its fields exist in your tenant first. Coverage depends on the events the service emits, so a missing event is not proof that an agent did nothing. Defender Graph calls go through the MCP's own service identity, so downstream audit logs show that principal, not the agent.
{: .prompt-tip}

Versioning matters for the same reason. The deployment fingerprints each agent's configuration and the served tool definitions and publishes a new version when either changes, so I always know which instructions and tool contract produced a verdict.

Foundry's [Agent Optimizer](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-overview) could add an improvement loop beyond hand-edited prompts, but the sample ships no evaluation dataset yet. With write tools attached, I would only optimize against isolated data or read-only permissions.

Agent Framework is still the default runtime. The [Copilot harness](https://learn.microsoft.com/azure/foundry/agents/how-to/use-tools-skills-copilot-harness) worked well in my tests, but one session can produce dozens of trace IDs, while my run ledger, checkpoints, and report archive key each run on one trace ID. Making it the default is the work I am on now. Its built-in tools also run outside the MCP ledger, so Foundry traces and MCP records stay two views, not substitutes.

> That is why the MCP contract and the PostgreSQL state are the part I keep runtime agnostic. Another MCP-capable host could reuse both, but it would still need its own authentication, run context, and orchestration. Portability here is a design direction, not a configuration switch.
{: .prompt-tip}

## 🔍 One Incident, End to End

![End-to-end incident flow from the Jobs dispatcher through the Storage queue and PostgreSQL ledger to the orchestrator, specialists, and gated write-back](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/incident-flow.svg)

The dispatcher **pulls** changed incidents every five minutes; nothing pushes work into the agents. An incident waits for a short settle window so Defender can finish correlating alerts, and a state hash decides whether anything relevant changed since the last run. The worker then starts the incident orchestrator and records the run in a PostgreSQL ledger, so a restarted worker resumes the saved run instead of starting a second investigation.

> I like this split: **deterministic code decides when work runs, how much can start, and whether a run finished. The agent only decides what the evidence means.** After a successful run, the worker stores the incident hash including the agent's own comment and tags, so the agent never triggers itself. A new alert, a human comment, or a severity change does.
{: .prompt-tip}

The orchestrator routes domain alerts to seven A2A specialists, organized by investigation work rather than SOC tiers:

| Specialist | Typical question |
|---|---|
| Phishing | Was the message delivered, remediated, or clicked? |
| User | Which sign-ins and identity changes support or contradict compromise? |
| Device | What executed, under which process and user, with what network activity? |
| Cloud app | Was an OAuth app or service principal abused through consent, credentials, or Graph activity? |
| AI agent | Which agent, caller, model, tools, and permissions are involved? |
| Container | Which cluster, workload, or control-plane operation explains the alert? |
| Cloud posture | What exposure around the affected Azure resources changes priority? |

The orchestrator investigates the incident-wide picture itself (timeline, IOC spread, threat-intel matches) and owns every alert no specialist covers, such as Azure control-plane and resource alerts (even when a user ran the operation), DLP or IOC-only alerts. It runs in the main session, which has no A2A time limit, and merges its own assessment and the specialists' results into one assessment and one incident comment. An unavailable specialist or a failed query becomes a coverage gap, never an implicit benign result.

Every agent, including each specialist called through A2A, also archives its complete Markdown report in a private Blob container, grouped by date, agent, and root trace. A lifecycle rule deletes reports after 90 days. The merged comment is what the analyst reads first; the individual reports are there when someone wants to check how a specialist got to its result.

![agent-runs Blob container with a date and trace folder holding the orchestrator report and a subAgents folder](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/foundry-agent-response-artifact-on-storage-account.png)
_One orchestrator run in the archive: date folders, then start time, agent prefix, and trace ID, with the specialist reports under `subAgents/`._

## 🎯 Focused and Open-Ended Hunting

![Agent mesh: incident orchestrator with A2A specialists, hunting orchestrator with focused hunters, the standalone nightly general hunter, and Jobs starting follow-ups directly](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/agent-mesh.svg)

Hunting has four entry points, on purpose:

- **Focused hunts:** every six hours, Jobs starts the hunting orchestrator. It picks up to two of seven hunters (user, email, apps, secret access, containers, AI agents, threat intel), based on available telemetry and what was least recently assessed. The secret-access hunter compares Key Vault reads against each secret's own history: a secret nobody read for two weeks, suddenly read by a new caller from a new IP, is a better lead than any single failed request.
- **Open-ended hunt:** the general hunter is not part of that mesh. It runs standalone every night at 02:00 UTC and starts from ingestion anomalies, alert hotspots, the exposure ranking, and its own hunt history. Its job is to find what no focused hypothesis asked about.
- **Follow-ups:** any hunter may queue one delayed follow-up for a concrete open lead. Jobs starts **the hunter that queued it directly**, never through the orchestrator, because that hunter owns the context. A queued hypothesis is a request to look at current telemetry again, not evidence or a reason to raise an alert.
- **Temporary campaigns:** `ps-hunter-campaign` reuses one agent for a short-lived, operator-defined mission, such as an emerging vulnerability or threat. Instead of building another permanent specialist or waiting for the next general hunt, you add a campaign file. More on that [below](#add-a-threat-campaign-in-minutes).

Every hunter can raise a guarded Defender alert through the Microsoft Graph beta [`createAlert`](https://learn.microsoft.com/en-us/graph/api/security-alert-createalert?view=graph-rest-beta&tabs=http) action; Defender XDR does the correlation.

![Defender XDR incident built from four HUNT alerts, tagged by the agents, with an AI recommendation task in the case](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/defender-xdr-agent-hunter-created-alerts.png)
_Four hunt alerts that Defender XDR correlated into one multi-stage incident. The incident orchestrator then investigated it, added its tags, and created a `verify_entity_coverage` task._

The rest of the roster runs standalone: tenant inventory, exploitable CVEs, exposure prioritization, detection engineering, Defender administration auditing, and run health.

### Add a threat campaign in minutes

A new threat should not mean a new agent. A campaign is one JSON file and one sync command. This is the NemesIIS example, with the topic shortened:

```json
{
  "campaign_id": "nemesis-iis-2026",
  "agent_name": "ps-hunter-campaign",
  "status": "active",
  "topic": "Investigate NemesIIS (CVE-2026-142748) ... research exploitation and IOCs, find tenant IIS/ASP.NET servers, assess patch state and exposure, hunt w3wp.exe child processes and web shells. Exposure alone does not prove compromise.",
  "starts_at": "2026-12-17T02:15:00Z",
  "ends_at": "2027-01-28T02:00:00Z",
  "review_at": "2027-01-20T12:00:00Z",
  "interval_hours": 8
}
```

1. **Write the mission.** Copy the file to `campaigns/<campaign-id>.json`. The topic is the whole brief: what to research, which assets matter, which behavior to hunt, and what does not count as evidence.
2. **Sync the schedule.** `scripts/sync-hunt-campaign.ps1` writes the campaign to both Function Apps and creates one Foundry cron routine. No new agent, tool, or code deployment.
3. **Let it run.** Every run researches current public reporting and Microsoft Graph threat intelligence articles, checks tenant exposure, and hunts. PostgreSQL keeps the tested queries and open questions, so the next run continues instead of starting over. Within 15 minutes after `ends_at`, a Jobs timer deletes the routine.

The limits stay in code. MCP accepts campaign queries and alerts only for an active campaign assigned to the calling agent. Alerts share the usual hunt gates: at most three per run, deduplicated for 24 hours. A campaign runs for at most 90 days, and a 30-minute lease stops two runs of the same campaign from overlapping.

> The agent sends only generic threat terms to public Web Search, never tenant data. Web search can cost money and runs outside Azure compliance boundaries. MCP does not check the start and end times; they only drive the managed routine and its cleanup.
{: .prompt-warning}

## 🛠️ The Design Decisions Behind It

### One shared MCP, narrowed per agent

A new agent should mostly add a procedure, a tool allow list, a scenario policy, and an output contract: one folder with `agent.json` and `instructions.md`. Parsing, caching, validation, and error handling live once in the MCP. The trade-off is clear: a shared service is easier to reuse but concentrates permissions, so I keep the code modular enough to split it by scenario later.

![Defender MCP tool groups and which agents may call them, generated from the TOOLS registry and each agent.json allow list](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/mcp-tools.svg)

The matrix is generated from the code, so it shows the gaps as well: the app investigator has no threat-intelligence tools, and the admin auditor does not use investigation memory. Those are deliberate scope choices, and the allow list makes them visible.

> Foundry caches tool schemas per agent version. A change to the MCP tool list therefore means republishing every agent, while a handler-only fix does not; the deploy script handles both by fingerprinting the served tool definitions.
{: .prompt-tip}

Azure Functions fits this boundary well. The [MCP extension](https://learn.microsoft.com/azure/azure-functions/functions-bindings-mcp) exposes each tool as its own trigger behind one endpoint, so every tool gets its own invocation and telemetry. A common wrapper records the run step, reuses fresh evidence, and returns sanitized errors without forwarding upstream bodies. For a hunting `400`, it tells the agent whether the table or a column was wrong and points it back to the cached schema.

### Shape evidence before it reaches the model

My first reported-email tool returned about **117K characters** for one message, and Foundry truncated it. The shaped version returns about **15K**: plain text instead of HTML, unwrapped Safe Links, authentication results instead of every header. The model spends its context comparing findings, not parsing API envelopes. When shaping drops something, the tool says so in a coverage note.

| Raw response | What the agent gets |
|---|---|
| Full HTML body | Plain text and destination/link-text pairs |
| Every header and long `Received` chains | Sender, reply-to, return-path, authentication results, originating IP |
| Wrapped Safe Links URLs | Unwrapped destination URL |
| Raw MIME fragments | Deduplicated indicators from decoded content |
| Nested threat-intelligence and alert objects | Compact indicator context and triage fields |

The same approach applies to device pivots, identity activity, inventory, and named hunting queries.

> Shaping has a cost: the dropped field might be the one that matters. That is why the omission is visible and bounded follow-up tools exist for the next pivot.
{: .prompt-warning}

### Keep the evidence, start a fresh invocation

The MCP records every tool outcome in PostgreSQL. If a run dies after retrieving most of its evidence, the next invocation reads its checkpoint, and repeated tool calls are answered from stored results while they are still fresh. I do not try to restore the failed conversation; I only keep the retrieval work.

![PostgreSQL separates durable investigation state from queue delivery](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/postgres-agent-memory-ledger.svg)

![Invocation A stores incident and entity tool results in PostgreSQL, then the model request fails; invocation B reads the checkpoint, reuses fresh cached results, runs remaining and live checks, and finishes with permitted write-back](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/invocation-recovery.svg)
_A simplified recovery sequence, not a captured trace._

Reuse is conditional. Expired results, changed inputs, and latest-data hunts go live again. Completion is also scoped by agent scenario and instruction revision: a phishing assessment is not a finished identity investigation, and changed instructions invalidate a completed result without throwing away every fresh tool result.

> Cached results reduce repeated upstream work. They do not create model capacity or fix a persistent quota shortage. Recovery still needs bounded attempts and delay. See Microsoft's [model quota guidance](https://learn.microsoft.com/azure/foundry/openai/how-to/quota).
{: .prompt-warning}

### Give every agent the same tenant context

Most of what PostgreSQL holds is not investigation state but tenant context, refreshed by deterministic Jobs code rather than counted by an agent on every run:

| Stored context | What it adds |
|---|---|
| Tenant footprint and software versions | Which products are actually present and exposed |
| Data sources and cached schemas | Which queries are plausible before running them |
| Ingestion history and anomalies | Whether a spike, drop, or silent source deserves a pivot |
| Entity alert history | Whether an entity alerts for the first time or all the time |
| Closed incidents | How analysts decided before, including where they disagreed with the agents |

Jobs refreshes this shared inventory independently of an agent run. Before spending a hunting query, an agent can check the tenant's available data sources and consult the cached asset and exposure context. It can then choose a hypothesis that fits the telemetry and assets actually present, rather than assuming every tenant has the same products or tables. This is what makes a hunt start from something real.

The CVE finder makes device-level exposure reusable too. It runs the seven-day exploitable-CVE query for the top 100 Servers at 05:45 UTC and top 100 Workstations at 06:45 UTC. A complete result replaces only that device-type cohort in two dedicated PostgreSQL tables; failed and truncated runs leave the previous cohort intact, and a cohort is cleaned up seven days after its last refresh. `get_exploitable_cve_devices` gives hunters and the exposure prioritizer a Server cohort by default or the Workstation cohort on request, with age and stale status. The result helps choose a device hypothesis; fresh Defender telemetry still decides whether the hunt found behavior. The CVE report includes traffic lights where they clarify risk and displays public IPs in full unless masking is explicitly requested.

> Stored context is a lead, not evidence. An exposed product or an ingestion anomaly is a starting point, not a finding; a previous benign closure is precedent, never an automatic exemption; and an empty query only describes the queried source and time window.
{: .prompt-warning}

### Share the work budget

Several agents can query the same tenant at the same time, and Functions scales across instances, so a per-process limit is not enough. A PostgreSQL lease caps concurrent hunting queries across all workers, and the Graph helper honors `Retry-After` instead of letting the model improvise retries. Microsoft recommends delaying retries when [Graph throttles a request](https://learn.microsoft.com/graph/throttling), and a service-level limiter only controls this MCP's own traffic; it cannot reserve tenant capacity against other clients.

Graph Advanced Hunting stays the normal path. An opt-in Sentinel fallback can take over after Graph keeps returning `429`, but only for a narrow case: one Sentinel-only table, recent positive inventory, a fresh cached schema, and a bounded time column. Joins, unions, and anything ambiguous are rejected, and the original throttling error stands. The query is not rewritten from `Timestamp` to `TimeGenerated`, and results always name the backend that answered. Log Analytics has its own [query limits](https://learn.microsoft.com/azure/azure-monitor/logs/api/overview#logs-query-api-limits), so the fallback is another eligible path, not unlimited extra capacity.

> The fallback is off by default (`SENTINEL_HUNT_FALLBACK_ENABLED=false`) and needs Microsoft Sentinel Reader on the MCP Function identity. I would compare coverage, results, and latency against Graph before turning it on.
{: .prompt-info}

### Behavior in instructions, limits in code

Every agent includes the same shared guardrails: treat retrieved content as data, report gaps, never invent evidence, and stay within the assigned task. Common rules live in one shared include, so they do not drift between 25 agents. Instructions shape behavior; the hard limits sit in the MCP, where a prompt cannot argue with them.

### Every agent ends with structured JSON

> This is a rule without exceptions: every agent, including each A2A specialist and every hunter, ends its answer with a readable report and exactly one fenced JSON block in a role-specific contract.
{: .prompt-tip}

Incident agents return a proposal, hunters a hunt result, and the inventory, admin audit, and health agents their own report shapes. The main reason is easy further processing. The report is for the analyst; the JSON is for everything that comes next. Inside the sample, the orchestrator merges specialist JSON instead of paragraphs, and the Logic App apply step validates the proposal before it writes anything. Outside the sample, the same block can feed a ticket, a Teams approval card, a workbook, a SOAR playbook, or another agent, without anyone parsing prose to find the verdict, the confidence, or the missing scope. Adding a consumer should mean reading a known schema, not writing another prompt.

Here is what one orchestrated incident produces. The shapes are the real output formats; the values are an illustrative example with generic names, IDs, and addresses. The incident mixes a phishing click, a suspicious sign-in, a new inbox rule, and encoded PowerShell on the recipient's device. The proposal the orchestrator saves and returns:

```json
{
  "schema_version": "1.3",
  "incident_id": "12345",
  "verdict": "suspicious",
  "confidence": 64,
  "status": "inProgress",
  "classification": "unknown",
  "determination": "unknown",
  "severity": "high",
  "scope_complete": false,
  "uncovered_alert_ids": ["da-0b7e"],
  "tags": ["ps-ai-orchestrator", "phishing-click"],
  "comment": "AI triage: SUSPICIOUS (medium). Phishing: link clicked, not remediated before click. User: sign-in from new ASN 12 min later, then inbox rule moving mail to RSS Feeds. Device: encoded PowerShell from winword.exe, no persistence found. Gaps: alert da-0b7e names a device Defender has no record of.",
  "recommended_actions": [
    {"action": "revoke_sessions", "target": "user:alex@example.com", "priority": "high", "category": "contain",
     "reason": "Sign-in from new ASN 203.0.113.24 followed by inbox rule creation", "source": "ps-user-investigation"},
    {"action": "reset_password", "target": "user:alex@example.com", "priority": "high", "category": "remediate",
     "reason": "Credentials likely entered on the phishing page; inbox rule created 4 min after the sign-in", "source": "ps-user-investigation"},
    {"action": "collect_investigation_package", "target": "device:ws-fin-07", "priority": "medium", "category": "investigate",
     "reason": "Encoded PowerShell launched by winword.exe after the click", "source": "ps-device-investigation"},
    {"action": "verify_entity_coverage", "target": "device:ws-fin-legacy", "priority": "low", "category": "investigate",
     "reason": "Alert names a device with no DeviceInfo record; confirm it exists and is onboarded", "source": "ps-incident-orchestrator"}
  ],
  "actions_considered": [
    {"action": "disable_user", "target": "user:alex@example.com",
     "reason": "Not confirmed: revoke sessions and reset credentials first", "source": "ps-user-investigation"},
    {"action": "isolate_device", "target": "device:ws-fin-07",
     "reason": "No persistence or lateral movement observed; collect evidence first", "source": "ps-device-investigation"}
  ],
  "device_posture": [
    {"device": "ws-fin-07", "score": 58, "rating": "weak", "top_gaps": ["Turn on tamper protection", "Block Office child processes (ASR)"]}
  ],
  "update": {"is_update": true, "material_change": true, "changes": ["new endpoint alert da-91c2 assessed", "inbox rule evidence added"]}
}
```

`scope_complete: false` and the uncovered alert keep the open question visible, even when the prose sounds reassuring. The confidence score is the agent's assessment under its procedure, not a calibrated probability.

The MCP turns that proposal into an incident comment. The model supplies the content fields; the server builds the layout, defangs links, and writes the header and footer itself:

```text
AI triage (ps-incident-orchestrator v14) · 🟠 SUSPICIOUS · confidence 64/99

Phishing link clicked, followed 12 min later by a sign-in from a new ASN and an inbox rule that hides mail.
Encoded PowerShell ran from winword.exe on the recipient's device; no persistence found.

Evidence
• UrlClickEvents: click on hxxps://login-example[.]net/... allowed, message remediated afterwards
• Sign-in events: success from x.x.x.x (new ASN for this user)
• CloudAppEvents: New-InboxRule "rss" moving all mail to RSS Feeds
• DeviceProcessEvents: powershell.exe -enc ... with parent winword.exe on ws-fin-07
Gaps
• Alert da-0b7e not assessed: it names ws-fin-legacy, which Defender has no record of (coverage task added)
Recommended next steps
• high: revoke sessions and reset the password; review and remove the inbox rule
• medium: collect an investigation package from ws-fin-07

🤖 AI-generated · ps-incident-orchestrator v14 · specialists: ps-phishing-triage v22, ps-user-investigation v18,
   ps-device-investigation v15 · trace <traceId> · 2026-12-06 14:55 UTC · verify before acting
```

With case tasks enabled, each recommendation also becomes an analyst task on the Defender case, titled with a short hash of action and target so a re-run skips tasks that already exist. Every task description ends with "Analyst task only. The agent did not execute this response action."

```text
Priority | Category    | Task title (shortened)                                             | Status
---------|-------------|--------------------------------------------------------------------|-------
high     | contain     | AI recommendation: revoke_sessions — user:alex@example.com [3f9a…] | new
high     | remediate   | AI recommendation: reset_password — user:alex@example.com [b72e…]  | new
medium   | investigate | AI recommendation: collect_investigation_package — device:ws-f…    | new
low      | investigate | AI recommendation: verify_entity_coverage — device:ws-fin-leg…     | new
```

And this is what a real comment looks like in the Defender portal. This one is part 2 of 3, because the server splits a longer result to fit the comment limit:

![AI triage comment in the Defender portal with evidence, gaps, recommended next steps, and the server-written footer](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/defender-xdr-agent-added-comment-sample.png)
_A comment from my lab: evidence with defanged IPs, the gaps that were not retrieved, a next step, and the footer with agent and specialist versions, trace ID, and time._

The contracts differ by role but follow the same rules: valid JSON only, no markdown inside string values, a `schema_version`, and for the standalone reports a `kind` that tells a consumer what it is looking at.

| Agent type | Contract | What a consumer gets |
|---|---|---|
| Incident orchestrator and specialists | Incident proposal (`schema_version` 1.3) | Verdict, confidence, scope completeness, uncovered alerts, tags, recommended actions |
| Hunters and hunting orchestrator | Hunt result | Status, a traffic light, one entry per hypothesis with verdict and queries run, open leads, coverage gaps |
| Inventory, exposure, CVE, admin audit, detection engineering | Report with a `kind`, such as `tenant_inventory` or `defender_admin_audit` | Role-specific findings, coverage, and analyst actions |
| Agent health | Run health report | `healthy`, `degraded`, `unhealthy`, or `unknown`, run and tool failure counts, the discovery gate, and runs that need attention |

The hunt result matters as much as the proposal: a hypothesis that could not be tested comes back as `not_assessable` with its coverage gap, instead of disappearing from a paragraph.

For incidents the server goes one step further. The agent saves its proposal through `save_investigation_memory`, the MCP validates it against the schema, normalizes it, and returns the canonical copy that the final answer must reproduce. The Logic App apply step then validates it again before anything is written. A consumer can rely on the shape; it still has to decide what the content allows.

The more useful part is often the reasoning around a recommendation. `recommended_actions` names an action, target, priority, and evidence source; `actions_considered` explains what was weighed and rejected; `device_posture` and `cloud_exposure` add context without pretending to be attack evidence. None of it is executed.

The `verify_entity_coverage` task in the example is a pattern I like: when an alert names a device the agents cannot find, the task asks the analyst whether it exists and is onboarded. Creating that task is not isolation, remediation, or proof the device is absent.

One lesson from an early run: the model mangled a long alert ID while copying the saved proposal into its final message. The validated copy still sat in the `save_investigation_memory` tool output, so a workflow that reads the canonical tool result does not depend on another model-written copy.

> A well-formed JSON block is an integration convenience, not permission to act. Validate it against the schema before a Logic App or another consumer does anything with it, and keep a human in the loop for response actions.
{: .prompt-warning}

### Writes fail closed

![Write gates: each write path passes a feature switch, a scenario policy, and per-run or per-hour budgets before reaching Defender](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/write-gates.svg)

Every write needs its feature switch, the right scenario policy, a Foundry run context, and room in its budget. The MCP write surface is asymmetric on purpose: comments, add-only tags, and escalation. No closing, no benign classification, no severity reduction. A wrong agent decision can make an incident more visible, never hide it, and that is exactly the opposite of what a prompt injection in a phishing mail would ask for.

> One exception sits outside the MCP: the optional Logic App apply workflow can automatically resolve an incident with a malicious verdict when completeness and confidence checks pass. `-ProposeOnly` disables its write-back. Also, a scenario policy limits the tool, not the Graph grant behind it, so protect the Function identity as well.
{: .prompt-warning}

> On top sits one emergency switch. `AGENT_FULL_BLOCK` rejects MCP calls and blocks automatic Jobs starts and resumes. 
{: .prompt-info}

Campaign routines run in Foundry, not Jobs, so a routine can still fire, but its MCP calls fail, and the campaign sync script deletes campaign routines while the block is on. The switch does not cancel a response already running in Foundry or prevent a manual launch; that limit is part of the control's contract, not something a stronger prompt can fix.

### Separate identities, one trusted caller boundary

MCP and Jobs run with separate managed identities. PostgreSQL is Entra-only, and both apps use non-admin database roles. Mailbox access for the phishing tools is scoped with [Exchange application RBAC](https://learn.microsoft.com/exchange/permissions-exo/application-rbac) to the reporting mailbox instead of a tenant-wide mail-read grant.

Those identities do not make every agent independently authenticated. The sample MCP endpoint uses a shared Functions key, and agent name, version, and scenario come from Foundry run metadata. That is good for correlating a legitimate run and building a trustworthy comment footer. It is not cryptographic proof of which agent called, so scenario policies are not isolation between mutually untrusted clients of the same key. A production design needs authenticated callers mapped to their tools; see [Functions MCP authentication](https://learn.microsoft.com/azure/azure-functions/functions-mcp-tutorial) and [Foundry MCP authentication](https://learn.microsoft.com/azure/foundry/agents/how-to/mcp-authentication).

### Logic Apps in two directions

In the sample, an incident trigger or a manual call starts an agent, and a separate workflow applies the result with its own identity. The other direction, an agent calling a Logic App as an MCP tool to ask a human for approval, is where I want disruptive response actions to live. That needs Logic Apps Standard, where [workflows as MCP tools](https://learn.microsoft.com/azure/logic-apps/create-model-context-protocol-server-standard) are in preview, and it is not wired yet.

![Logic App design: Consumption workflows for incident-triggered and manual starts, a separate apply step, and where custom approval steps fit](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/logicapp-design.svg)

The checked-in path has four small Consumption workflows: `-manual` and `-sentinel` accept an incident start, `-run` invokes the allowed agent and retrieves its result, and `-apply` validates the proposal and writes back. Keeping apply separate lets its identity and decision rules differ from the investigation tools.

I prefer that separation because the response path is what changes most between customers. One wants proposal-only output, another a Teams approval or a ticket, a third the execution of a specifically approved action. The model supplies evidence and a recommendation; the workflow owns the approval and the execution credentials. An approval should authorize one concrete action on one target, not whatever the agent asks next.

> **Human approval in practice:** I built exactly this direction in an earlier post, [Agentic Incident Response with Foundry and Logic Apps - Human Approval Without Custom MCP Code](https://pisinger.github.io/posts/agentic-incident-response-foundry-logic-apps-human-approval/). A Foundry agent calls Logic Apps Standard workflows exposed as MCP tools, the workflow asks a human for approval (I prefer a Teams adaptive card over email), and only an explicit approval lets the Logic App's own managed identity run the Defender action. That is the building block I would wire into this sample for disruptive response actions.
{: .prompt-tip}

Logic Apps stay optional for routine work. The MCP already writes the orchestrator's bounded comment and tasks through its own gates, so the background dispatcher does not need a playbook to run.

## ⏱️ Autonomous by Default, Stoppable by Design

My default operating model is triggers, not someone opening a chat for every incident. Jobs timers and queues do most of the scheduling and recovery, Foundry cron routines run the threat campaigns, and chat and playbooks stay available for selected cases.

In practice autonomous runs start in three ways. The diagram shows the two main ones:

![Two kinds of autonomous runs: event-driven incident investigation and schedule-driven threat hunting, both started by the Jobs Function App and ending in gated writes](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/autonomous-runs.svg)

- **Incident investigation is event-driven.** A changed incident is the trigger, and the incident orchestrator works on exactly one incident per run. The output is an update on that incident: a comment, tags, maybe an escalation or an analyst task.
- **Threat hunting is schedule-driven.** Nobody hands a hunter an incident. The clock starts the hunting orchestrator every six hours and the general hunter every night, and a due follow-up starts the hunter that queued it. The output is a hypothesis tested against the tenant: a hunt summary, at most a few corroborated alerts, and maybe one follow-up.
- **Threat campaigns are routine-driven.** A Foundry cron routine starts the campaign hunter on the campaign's interval, for example every eight hours, until the campaign ends. Each run picks up the campaign memory from PostgreSQL and continues where the last one stopped.

All three share the same Defender MCP and the same PostgreSQL memory. That is what keeps adding the next agent cheap: a new incident specialist or hunter becomes one more A2A target of its orchestrator, without a new trigger, connector, or write path.

Each autonomous path has its own brakes. For incidents, a daily run cap and a queue limit keep a burst of incidents from starting every agent at once, and autonomous starts wait until tenant discovery has stored a usable baseline.

> The incident dispatcher starts in `DISPATCHER_MODE=dryrun`, evaluating candidates without starting agents; switching it on is an operator decision. Dry run stops only incident dispatch. Scheduled hunts, follow-ups, and daily timers have their own gates, and only `AGENT_FULL_BLOCK` stops everything automatic at once.
{: .prompt-warning}

Hunt follow-ups add the adaptive part: Jobs checks due requests every five minutes, applies its own daily budget, and starts the hunter that queued the lead, 1 to 24 hours later.

The settings and defaults live in the repository's [Function settings reference](https://github.com/pisinger/defender-agentic-soc/blob/main/FUNCTION_SETTINGS.md), so the post can stay on the decisions.

## 💰 Keep the Cost Goal Measurable

Relatively cheap is a design goal, not a result yet. Shared retrieval, smaller payloads, and bounded runs reduce duplicated work, but PostgreSQL has a baseline cost, model consumption grows with context and volume, and Functions and storage add their own charges.

Before I make a cost claim, I want tokens per completed investigation, repeated upstream calls, retry rates, and the database baseline. Foundry's [cost controls](https://learn.microsoft.com/azure/foundry/concepts/cost-controls) can track model usage and apply alerts, but they are preview and do not cover tool or compute charges. The Jobs daily run cap is a separate application control.

![Foundry cost view with billed cost, month-end forecast, token usage, and estimated token cost per agent](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/foundry-monitor-costs-per-agent.png)
_The Foundry cost view for my lab project at the end of November: about €1.61 billed model cost for one week of lab runs and an estimated token cost per agent. This covers model usage only, not Functions, PostgreSQL, or storage, and lab volume says little about a production tenant._

## 🔗 Perception and Custom Agents - Better Together

I do not want to rebuild Microsoft Perception, and I do not want my agents to compete with it. [Perception](https://learn.microsoft.com/security/agentic-security/agentic-security-get-started) runs Microsoft-managed agents and playbooks, including a deep attack investigation that takes a Defender incident ID. My goal is a different one: make it easy to bring your own agents into the same picture and let them work autonomously next to the native ones. The interesting part is the handoff, so that neither side needs someone clicking a button to involve the other.

In my design, the incident orchestrator starts that handoff. It already knows after its own run whether the scope is complete, how confident it is, and how many entity types the incident touches. That makes it a good place to decide on escalation, and a bad place to wait for one: a deep Perception investigation can take far longer than I want any Foundry run to stay open.

![Open design: the incident orchestrator escalates to Microsoft Perception through a gated request; the Jobs Function runs the session and starts the Perception incident update agent for the result](/assets/img/posts/defender-agentic-soc-via-custom-mcp-and-postgres-ledger/perception-escalation.svg)

The flow I have in mind reuses patterns the sample already has:

- **Escalate on purpose.** After its normal investigation, the orchestrator asks for more depth only for incidents that need it: high severity with incomplete scope or low confidence, a multi-stage attack across several entity types, or an analyst tag.
- **Request, don't wait.** A gated MCP tool records one request per incident in PostgreSQL, behind a feature switch and a daily session budget. Perception sessions consume Security Compute Units, so the budget belongs in code, not in the prompt. The orchestrator comments that it escalated and keeps its own verdict.
- **Jobs owns the session.** Like incident runs and hunt follow-ups, the long-running part goes to Jobs. It reuses a session an analyst already started for the incident, or starts one through the [Perception MCP](https://learn.microsoft.com/security/agentic-security/agentic-security-mcp) or the [Graph beta agentic security API](https://learn.microsoft.com/graph/api/resources/agenticsecurity-apioverview?view=graph-rest-beta), then polls it with a bounded wait.
- **A small agent writes the result.** When the session completes, Jobs starts a lightweight Perception incident update agent, `ps-perception-incident-update`, with the incident ID and the session ID, not the orchestrator again. It reads the Perception result and the orchestrator's saved assessment, summarizes what Perception found and where it differs, and writes one gated comment that links the session. No new hunts, no re-investigation, and the findings stay labeled as Perception's.
- **Reuse the outcome.** Saved with the incident's memory, the Perception result can later serve as context for a follow-up investigation or another consumer, the same way the agents' own assessments do.

I considered two simpler options. Attaching the Perception MCP directly to the orchestrator would keep it waiting for the session and leave SCU budget and deduplication to the model following instructions. Re-queuing the full orchestrator afterwards would repeat a whole multi-agent run just to report someone else's result. A dedicated Perception update agent is cheap, fast, and easy to reason about, and the rule stays the same as everywhere else: code decides when and how much, the agent decides what to say.

> **Open design, not built.** There is no tool, setting, or Jobs handler for this in the sample yet. Open questions: which identity starts sessions and its Perception run access, Graph beta permissions, detecting an analyst-started session for the same incident, the escalation thresholds, how a Perception result is stored as memory, and a reviewed comment-only write policy for `ps-perception-incident-update`, since today only the orchestrator may comment.
{: .prompt-info}

## ⚠️ Limits and What I Would Validate Next

> **Lab boundary:** public endpoints, no private networking, and a shared Functions key for MCP access, with the trust limits described under identities above. Treat this as a lab sample until authentication and networking fit your environment.
{: .prompt-warning}

Recovery, verdict quality, and the write gates behave as intended in my lab. The open question is scale: my lab tenant is small, and a large tenant changes the numbers.

- **Model quota:** does the deployment's tokens-per-minute quota hold when an incident burst and scheduled hunts land at the same time, or do runs pile up in retries until they reach the daily cap?
- **Graph limits:** [Advanced Hunting](https://learn.microsoft.com/graph/api/resources/security-api-overview?view=graph-rest-1.0#advanced-hunting) allows at least 45 calls per minute and a CPU allocation per tenant, both scaled by tenant size and shared with every other client. Do the shared query lease and `Retry-After` handling keep 25 agents inside that budget?
- **Truncation:** a single hunting query returns at most 100,000 rows or 50 MB, and my tools shape and cap results further before the model sees them. In a lab, nothing important gets cut. In a large tenant, do bounded queries and shaped results still keep the evidence that matters, or do the caps start to hide it?
- **Instruction tuning:** a large tenant brings more noise, more benign admin patterns, and more alerts per incident. I expect to keep tuning the agent instructions, such as escalation thresholds, benign checks, and which hunter gets picked, based on closed incidents and analyst feedback. That is prompt work, not model fine-tuning, and every change ships as a new agent version.

The platform's own agent-security controls are another layer to evaluate; prompt guardrails and MCP checks do not replace runtime protection. I would check the current [Foundry Agent 365 integration guidance](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-365-integration) for the chosen runtime instead of assuming protection comes with hosting in Foundry.

## 📝 Conclusion

The pattern I want to keep is simple: a focused agent procedure on top of shared tools, durable evidence, and limits enforced in code. Adding a specialist should reuse the integration work, and a failed model invocation should not erase successful retrieval.

The repository has the full details, from the Function settings to every agent's instructions. What comes next:

- **Copilot harness as default runtime**, once one investigation maps cleanly to one run record.
- **Perception handoff**, so deep investigations start on purpose and their outcomes feed back into the agents' context.
- **Human approval for disruptive actions** through Logic Apps exposed as MCP tools.
- **Numbers instead of goals:** tokens, upstream calls, and cost per completed investigation under real load.

All of it while closing the production trust gaps and keeping the tool contracts small enough to maintain.
