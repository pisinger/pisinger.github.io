---
title: What Microsoft Perception Agents Hunt For and How to Reveal It
author: pit
date: 2026-12-21
categories: [blogging]
tags: [microsoft-perception, ai-agents, agentic-soc, defender-xdr, microsoft-sentinel, advanced-hunting, kql, cloudappevents, graph-api, audit-log, detection-engineering, nemesiis]
render_with_liquid: false
---

I have been working with Microsoft Perception since early November as part of the preview, mostly through its MCP server driven from GitHub Copilot, which is my default way in. It is still a fairly new topic, but it comes up more and more often in customer conversations. 

A lot happens behind each session: the Attack Investigation Agent pivots through sign-ins and cloud app activity, the Detection Authoring Agent drafts detections, and the Posture Prioritization Agent scores exposure. 

> The session outputs show what the agents concluded, but I was curious about something else: **what are these agents actually hunting for?** Partly to understand them, and partly, I admit, to peek over their shoulder for ideas for my own hunting.
{: .prompt-info}

There is no fixed list to look up. I would expect some queries to come straight from the agents' instructions or playbooks, but most of the hunting to be model driven, with the agents writing queries as they go, so the KQL varies from run to run. Microsoft's [operations guidance](https://learn.microsoft.com/security/agentic-security/operations/supervise-and-measure#verify-and-dispute-agent-conclusions) reflects that: the queries the Attack Investigation Agent runs are not documented, and consequential findings should be reproduced with your own hunting. I wanted to understand how these agents behave: which tools they call, what they query, and in what order.

Honestly, I did not expect to find the KQL at all. I knew full query text from the Sentinel data lake exploration tools: when you run `query_lake` yourself, or one of your custom agents in Foundry does, the query is audited in `CloudAppEvents`. But I was pretty sure the Perception agents don't rely on data lake exploration. They hunt in Advanced Hunting through the Defender triage tools, and that path is not audited the same way. When I use the Defender triage MCP from within GitHub Copilot, my `RunAdvancedHuntingQuery` calls are not recorded as Sentinel AI tool runs. They show up only as Graph calls to `security/runHuntingQuery` in `GraphAPIAuditEvents`, which records the endpoint but not the query payload.

> Surprisingly, for Perception the Defender triage tools are audited, including the full KQL. Every `RunAdvancedHuntingQuery` call by a Perception agent lands in `CloudAppEvents` as a Sentinel AI tool run, with the query in its input parameters. The same tool used by you through the Defender triage MCP is not.
{: .prompt-info}

The permissions granted during agent setup also tell you where else to look: Defender unified RBAC for the agent user, and regular Microsoft Graph application permissions and Azure roles for the agent identity. 

> All queries in this post, plus a few more, with generalized sample results, are in the [Perception agent hunting query pack](https://github.com/pisinger/hunting/blob/main/perception-agent-hunting.md).
{: .prompt-tip}

## 🧭 Where agent hunting is recorded

The records are `SentinelAIToolRunStarted` and `SentinelAIToolRunCompleted` under the `Sentinel` workload. They cover every tool call that goes through the Sentinel tool layer, by people and by agents. Most tool names match the [triage collection](https://learn.microsoft.com/azure/sentinel/datalake/sentinel-mcp-triage-tool) of the Sentinel MCP server (`https://sentinel.microsoft.com/mcp/triage`), plus `query_lake` and `search_tables` from the [data exploration collection](https://learn.microsoft.com/azure/sentinel/datalake/sentinel-mcp-data-exploration-tool) (`https://sentinel.microsoft.com/mcp/data-exploration`). Data exploration tool runs are recorded for everyone, whether you call them yourself or a custom agent does. The triage tools are different: the agents use the same ones you can connect to from your own MCP client, but only Perception's calls are recorded here, yours are not. The records land in `CloudAppEvents` with the operation in `ActionType` and the full audit record in `RawEventData`. The fields that matter:

- `UserId` is the caller. Agents appear as `SecurityCopilotAgentUser-<id>`; the GUID in that UPN is not the agent's Entra object ID.
- `AccountDisplayName` and `AccountObjectId` resolve the caller to the agent name, such as `Attack Investigation Agent`, and its real object ID.
- `ToolName` is the tool, for example `RunAdvancedHuntingQuery`, `GetAlertById`, or `FetchAdvancedHuntingTablesDetailedSchema`.
- `InputParameters` holds the tool input. For `RunAdvancedHuntingQuery`, that is the KQL itself, in `kqlQuery`; for `query_lake`, it is in `query`, together with the `workspaceId`.

To check which callers in your tenant have their KQL recorded, this query covers both hunting tools, Advanced Hunting through the Defender triage tools and the Sentinel data lake through `query_lake`, and counts the runs that carry a query per user, agent, and tool:

```kql
CloudAppEvents
| where Timestamp > ago(30d)
| where ActionType == "SentinelAIToolRunCompleted"
| extend R = RawEventData
| extend ToolName = tostring(R.ToolName)
| where ToolName in ("RunAdvancedHuntingQuery", "query_lake")
| extend Input = parse_json(tostring(R.InputParameters))
| project Timestamp, ToolName,
    Source = iff(ToolName == "query_lake", "Sentinel data lake", "Advanced Hunting"),
    User = tostring(R.UserId), Agent = AccountDisplayName,
    Workspace = tostring(Input.workspaceId),
    Query = coalesce(tostring(Input.query), tostring(Input.kqlQuery)),
    TablesRead = R.TablesRead, DurationMs = toint(R.ExecutionDuration),
    Failure = tostring(R.FailureReason)
| order by Timestamp desc
| where isnotempty(Query)
| summarize count() by User, Agent, ToolName
```

The result has two kinds of rows. **RunAdvancedHuntingQuery** rows come from the Perception agent users (SecurityCopilotAgentUser-<id>) and **query_lake** rows come from people and custom agents that query the data lake, so you see them only if your tenant is onboarded to the Sentinel data lake, not on ISOC. Advanced Hunting queries you run yourself through the Defender triage MCP are missing; their only trace is a Graph call in GraphAPIAuditEvents. To read the queries themselves, remove the final `summarize`.


```text
User                                           | Agent                        | ToolName                | count_
-----------------------------------------------|------------------------------|-------------------------|-------
SecurityCopilotAgentUser-<agent-a>@contoso.com | Detection Authoring Agent    | RunAdvancedHuntingQuery | 447
SecurityCopilotAgentUser-<agent-b>@contoso.com | Attack Investigation Agent   | RunAdvancedHuntingQuery | 189
SecurityCopilotAgentUser-<agent-c>@contoso.com | Posture Prioritization Agent | RunAdvancedHuntingQuery | 120
john.doe@contoso.com                           | John Doe                     | query_lake              | 18
SecurityCopilotAgentUser-<agent-d>@contoso.com | Threat Intelligence Agent    | RunAdvancedHuntingQuery | 5
```

> **Agent user versus agent identity** - the most important distinction in this whole exercise. Every agent shows up in `IdentityInfo` twice, usually under the same display name: once as an **agent user** (Type `User`, UPN `SecurityCopilotAgentUser-<guid>`) and once as an **agent identity** (Type `ServiceAccount`, a service principal). The agent user is what Defender's unified RBAC (URBAC) authorizes, so hunting through the Sentinel tools, Defender API reads, and incident actions run under it. Direct Graph and Azure calls run under the agent identity. The audit records name them differently, too: tool runs and Defender actions carry the agent user's `AccountObjectId`, while Graph calls by the agent identity appear only in `GraphAPIAuditEvents.ServicePrincipalId`. If you search for one ID only, you see half of an agent.
{: .prompt-warning}

To see which agents exist in the first place, `AgentsInfo` lists every Perception agent with its platform set to `Microsoft Perception`. Its `EntraAgentID` is the agent identity, which makes it a good starting point for the Graph and Azure side later in this post:

```kql
AgentsInfo
| where Timestamp > ago(30d)
| where Platform == "Microsoft Perception"
| summarize arg_max(Timestamp, *) by AgentId
// EntraAgentID is the agent identity (service principal), not the SecurityCopilotAgentUser- agent user
| project Name, EntraAgentID, LifecycleStatus, CreatedDateTime, LastUpdatedDateTime,
    Description = substring(Description, 0, 100)
| order by CreatedDateTime asc
```

```text
Name                                  | EntraAgentID     | LifecycleStatus | CreatedDateTime | Description
--------------------------------------|------------------|-----------------|-----------------|--------------------------------------------------------------
Global.Microsoft.Defender.TriageAgent | <agent-identity> | Active          | 2026-11-04      | Triage Agent hybrid variant - deterministic Security Copilot…
Main Agent                            | <agent-identity> | Active          | 2026-11-04      | Perception entry point. Routes user input to an agentic play…
Posture Prioritization Agent          | <agent-identity> | Active          | 2026-11-04      | The single Defender posture agent — maps a threat/exposure i…
Attack Investigation Agent            | <agent-identity> | Active          | 2026-11-04      | Security Attack Investigation Agent - Runs a full investigat…
Recon Agent                           | <agent-identity> | Active          | 2026-11-04      | Reconnaissance Agent - Discovers bounded Azure and Entra foo…
Detection Authoring Agent             | <agent-identity> | Active          | 2026-11-04      | Assesses detection coverage against a given threat context (…
Threat Intelligence Agent             | <agent-identity> | Active          | 2026-11-04      | Threat intelligence agent — dispatches to specialized skills…
Identity Risk Reduction Agent         | <agent-identity> | Active          | 2026-11-20      | Production executor for explicitly routed, registered identi…
Web App Pen Test Agent                | <agent-identity> | Active          | 2026-12-16      | Engagement-scoped web application penetration testing orches…
Web App Risk Reduction Agent          | <agent-identity> | Active          | 2026-12-16      | Submits already-authored Simple plans unchanged for approval…
Risk Reduction Agent                  | <agent-identity> | Active          | 2026-12-16      | Risk reduction agent. Enriches prioritized posture actions o…
```

## 📊 How much each agent hunts

The first view counts `RunAdvancedHuntingQuery` runs per agent:

```kql
CloudAppEvents
| where Timestamp > ago(30d)
| where ActionType == "SentinelAIToolRunCompleted"
| extend R = RawEventData
| where tostring(R.ToolName) == "RunAdvancedHuntingQuery"
| where tostring(R.UserId) startswith "SecurityCopilotAgentUser-"
| extend DurationMs = tolong(R.ExecutionDuration),
    Kql = tostring(parse_json(tostring(R.InputParameters)).kqlQuery)
| summarize Runs = count(), DistinctQueries = dcount(hash_sha256(Kql)), ActiveDays = dcount(bin(Timestamp, 1d)),
    P95DurationSec = round(percentile(DurationMs, 95) / 1000.0, 1)
    by AgentName = AccountDisplayName
| order by Runs desc
```

```text
AgentName                    | Runs | DistinctQueries | ActiveDays | P95DurationSec
-----------------------------|------|-----------------|------------|---------------
Detection Authoring Agent    | 447  | 399             | 3          | 8.4
Attack Investigation Agent   | 189  | 185             | 2          | 9.1
Posture Prioritization Agent | 120  | 87              | 3          | 7.7
Threat Intelligence Agent    | 5    | 5               | 3          | 14.9
```

`DistinctQueries` close to `Runs` means an agent writes a new query almost every time rather than replaying a fixed set. The Posture Prioritization Agent repeats more of its queries (120 runs, 87 distinct), which fits the expectation that some queries come from fixed instructions. That variety is what made reading the queries worthwhile.

> **Perception does not bypass the usual API limits.** Its hunting goes through the same Graph endpoint, `security/runHuntingQuery`, so the [Advanced Hunting API quotas](https://learn.microsoft.com/graph/api/resources/security-api-overview?view=graph-rest-1.0#quotas-and-resource-allocation) apply: at least 45 calls per minute per tenant, plus a CPU allocation based on tenant size. In my tenant, 104 of 761 agent runs (14%) failed with HTTP 429, 90 of them from the Attack Investigation Agent. A throttled query can leave a gap in an investigation, so check `FailureReason` before you rely on the outcome. The query for that is in the [query pack](https://github.com/pisinger/hunting/blob/main/perception-agent-hunting.md#failed-hunting-runs-by-cause).
{: .prompt-warning}

## 🔍 Tables per agent

Because the KQL is in the record, the next step is to pull out the tables. There is no parser for this in KQL, so I use a heuristic: identifiers that start a pipeline (at an unindented line start, or after `union`, `join`, `let`, or an opening parenthesis), minus names defined with `let`. My first version also matched indented lines and picked up the last column of multi-line `project` lists; after tightening it, every name it returned was a real table.

```kql
CloudAppEvents
| where Timestamp > ago(30d)
| where ActionType == "SentinelAIToolRunCompleted"
| extend R = RawEventData
| where tostring(R.ToolName) == "RunAdvancedHuntingQuery"
| where tostring(R.UserId) startswith "SecurityCopilotAgentUser-"
| extend RunId = tostring(R.Id), Kql = tostring(parse_json(tostring(R.InputParameters)).kqlQuery)
// heuristic: identifiers that start a pipeline (unindented line start, after union/join/let/open parenthesis), minus names defined with let
| extend Candidates = extract_all(@"(?m)(?:^|\bunion\s+(?:kind\s*=\s*\w+\s+)?(?:withsource\s*=\s*\w+\s+)?|\bjoin\s+(?:kind\s*=\s*\w+\s+)?\(?\s*|\blet\s+\w+\s*=\s*(?:materialize\s*\(\s*)?|\(\s*)([A-Z][A-Za-z0-9_]+)\s*(?:\r?\n\s*\||\|)", Kql),
    LetNames = extract_all(@"\blet\s+([A-Za-z_][A-Za-z0-9_]*)\s*=", Kql)
| mv-expand Table = set_difference(Candidates, LetNames) to typeof(string)
| where isnotempty(Table)
| summarize Queries = dcount(RunId), FirstUsed = min(Timestamp), LastUsed = max(Timestamp)
    by Agent = AccountDisplayName, Table
| order by Agent asc, Queries desc
```

```text
Agent                        | Table                                  | Queries | FirstUsed           | LastUsed
-----------------------------|----------------------------------------|---------|---------------------|--------------------
Attack Investigation Agent   | CloudAppEvents                         | 76      | 2026-12-03 07:15:18 | 2026-12-04 12:07:46
Attack Investigation Agent   | EntraIdSignInEvents                    | 31      | 2026-12-03 07:15:17 | 2026-12-04 12:08:21
Attack Investigation Agent   | AlertInfo                              | 15      | 2026-12-03 07:17:16 | 2026-12-04 12:08:03
Attack Investigation Agent   | AlertEvidence                          | 14      | 2026-12-03 07:17:16 | 2026-12-04 12:07:47
Attack Investigation Agent   | AADSignInEventsBeta                    | 12      | 2026-12-03 07:17:23 | 2026-12-04 12:02:51
Attack Investigation Agent   | CloudAuditEvents                       | 10      | 2026-12-04 11:42:13 | 2026-12-04 12:07:47
Detection Authoring Agent    | DeviceProcessEvents                    | 129     | 2026-12-03 07:52:58 | 2026-12-16 13:58:09
Detection Authoring Agent    | DeviceNetworkEvents                    | 34      | 2026-12-03 07:53:00 | 2026-12-16 13:57:57
Detection Authoring Agent    | EmailEvents                            | 34      | 2026-12-15 10:14:56 | 2026-12-15 10:32:24
Detection Authoring Agent    | AlertInfo                              | 28      | 2026-12-03 08:25:17 | 2026-12-16 13:44:10
Detection Authoring Agent    | DeviceFileEvents                       | 21      | 2026-12-03 07:53:01 | 2026-12-16 13:56:24
Detection Authoring Agent    | W3CIISLog                              | 18      | 2026-12-16 09:21:11 | 2026-12-16 13:57:46
Posture Prioritization Agent | ExposureGraphNodes                     | 62      | 2026-12-03 08:06:21 | 2026-12-16 13:12:25
Posture Prioritization Agent | ExposureGraphEdges                     | 58      | 2026-12-03 08:06:36 | 2026-12-16 13:12:20
Posture Prioritization Agent | DeviceInfo                             | 22      | 2026-12-03 08:06:20 | 2026-12-16 13:00:33
Posture Prioritization Agent | AgentsInfo                             | 17      | 2026-12-03 08:06:20 | 2026-12-16 12:57:41
Posture Prioritization Agent | DeviceTvmSoftwareVulnerabilitiesKB     | 15      | 2026-12-03 08:06:35 | 2026-12-16 12:57:26
Posture Prioritization Agent | DeviceTvmSecureConfigurationAssessment | 13      | 2026-12-03 08:06:47 | 2026-12-16 12:57:26
Threat Intelligence Agent    | ThreatIntelIndicators                  | 5       | 2026-12-03 07:43:31 | 2026-12-16 12:34:14
```

The excerpt shows the top tables per agent; in the last 30 days, the Detection Authoring Agent touched 29 tables, the Attack Investigation Agent 25, the Posture Prioritization Agent 15, and the Threat Intelligence Agent only `ThreatIntelIndicators`. The pattern matches the roles: the Attack Investigation Agent works in `CloudAppEvents`, the sign-in tables, alerts, and Azure audit events, the Detection Authoring Agent spreads across device, email, and web server logs, and the Posture Prioritization Agent stays in the exposure graph, device inventory, and vulnerability tables. The Posture Prioritization Agent also queries `AgentsInfo`, so AI agents are part of the posture it ranks. A variant in the query pack keeps only tables an agent used for the first time in the last seven days, which shows when an agent's scope changes.

## 📚 Query library

Tables show where an agent looks; the queries show how it thinks. The query library groups the agents' hunting queries by shape: datetimes, string literals, numbers, and whitespace are normalized, so reruns with new values fall into one row, and `SampleKql` keeps one full query per shape.

```kql
CloudAppEvents
| where Timestamp > ago(30d)
| where ActionType == "SentinelAIToolRunCompleted"
| extend R = RawEventData
| where tostring(R.ToolName) == "RunAdvancedHuntingQuery"
| where tostring(R.UserId) startswith "SecurityCopilotAgentUser-"
| extend Kql = tostring(parse_json(tostring(R.InputParameters)).kqlQuery)
// query shape: datetimes, string literals, numbers and whitespace normalized so reruns with new values group together
| extend Shape = replace_regex(Kql, @"datetime\([^)]*\)", "datetime(<t>)")
| extend Shape = replace_regex(Shape, @"""[^""]*""|'[^']*'", "<s>")
| extend Shape = replace_regex(Shape, @"\b\d+(\.\d+)?[dhms]?\b", "<n>")
| extend Shape = replace_regex(Shape, @"\s+", " ")
| summarize Runs = count(),
    FirstRun = min(Timestamp), LastRun = max(Timestamp), SampleKql = take_any(Kql)
    by Agent = AccountDisplayName, ShapeId = substring(hash_sha256(Shape), 0, 12)
| extend Preview = substring(replace_regex(SampleKql, @"\s+", " "), 0, 120)
| project Agent, ShapeId, Runs, FirstRun, LastRun, Preview, SampleKql
| order by Runs desc
```

```text
Agent                        | Runs | LastRun    | Preview
-----------------------------|------|------------|--------------------------------------------------------------------------
Detection Authoring Agent    | 15   | 2026-12-16 | AlertInfo ¦ where Timestamp > ago(14d) ¦ summarize Count=count() by Titl…
Detection Authoring Agent    | 7    | 2026-12-16 | DeviceProcessEvents ¦ where Timestamp > ago(1d) ¦ summarize dailyRows=co…
Detection Authoring Agent    | 2    | 2026-12-03 | CloudAuditEvents ¦ where Timestamp > ago(30d) ¦ distinct ActionType ¦ ta…
Detection Authoring Agent    | 2    | 2026-12-16 | let MinimumFailures = 10; let SequenceWindow = 15m; let Events = Identit…
Posture Prioritization Agent | 3    | 2026-12-16 | let DeviceScoringSource = () { // Device impact v2: critical asset 15 + …
Attack Investigation Agent   | 2    | 2026-12-04 | let acct='<guid>'; CloudAppEvents ¦ where Timestamp between (datetime(20…
```

In the last 30 days, 761 agent hunting runs produced 662 distinct shapes. Reading them was the most instructive part of this work:

- **Detection Authoring Agent** explores first, then backtests every draft, meaning it runs the draft rule over past data to see how often it would have fired. It starts by listing the `ActionType` values a table actually contains. Each draft detection then runs over the last 14 days in one-hour buckets and returns total hits, the peak hour, the median per hour, and how many hours had any hits, which separates constant noise from rare spikes. Together, that is an alert-volume estimate. It compares that with the median alert count per existing rule in `AlertInfo`. The detection forms filter on `ingestion_time()`, and the drafts ship with empty allowlists as tuning hooks. This backtest is one of its NemesIIS drafts, more on that below:

```kql
let ApprovedTestDevices = dynamic([]);
DeviceEvents
| where Timestamp > ago(14d)
| where ActionType == "AntivirusDetection" and isnotempty(DeviceId)
| where not(DeviceId in~ (ApprovedTestDevices))
| extend ThreatName = tostring(parse_json(AdditionalFields).ThreatName)
| where ThreatName has_any ("IISNemes", "IISMemLeak", "IISAuthBypass")
| summarize _bucketHits = count() by bin(Timestamp, 1h)
| summarize totalHits = coalesce(sum(_bucketHits), 0), peakWindowHits = coalesce(max(_bucketHits), 0),
    medianWindowHits = todouble(coalesce(percentile(_bucketHits, 50), 0)), bucketsWithHits = count()
```

- **Attack Investigation Agent** writes queries that work on either sign-in schema: `union isfuzzy=true` over `EntraIdSignInEvents` and `AADSignInEventsBeta`, with every column read through `column_ifexists()`, narrowed to a ten-minute burst window and one account.
- **Posture Prioritization Agent** runs its scoring model in KQL with the weights in comments, such as `// Device impact v2: critical asset 15 + business importance 8 + device type 2`, which makes its ranking reviewable rather than a black box.

> The agents' KQL contains the values they investigated: UPNs, object IDs, device names, and IP addresses. Treat these audit records and anything you build from them as sensitive as the incidents themselves, and generalize before sharing.
{: .prompt-warning}

## 🧪 KQL technique survey

With 662 shapes, reading every query is not practical. The technique survey flags KQL patterns per agent, which tells me where to start reading. The flags are simple `has` and regex checks, so treat the counts as approximate.

```kql
CloudAppEvents
| where Timestamp > ago(30d)
| where ActionType == "SentinelAIToolRunCompleted"
| extend R = RawEventData
| where tostring(R.ToolName) == "RunAdvancedHuntingQuery"
| where tostring(R.UserId) startswith "SecurityCopilotAgentUser-"
| extend Kql = tostring(parse_json(tostring(R.InputParameters)).kqlQuery)
| extend F = pack_array(
    iff(Kql has "ingestion_time()", "ingestion_time()", ""),
    iff(Kql has "materialize(", "materialize()", ""),
    iff(Kql matches regex @"(?m)(^|\s)//\s", "comments", ""),
    iff(Kql has "set truncationmaxsize" or Kql has "set deferpartialqueryfailures", "set options", ""),
    iff(Kql has "make-series" or Kql has "series_", "time series", ""),
    iff(Kql has "percentile", "percentile", ""),
    iff(Kql has "arg_max", "arg_max", ""),
    iff(Kql has "row_window_session" or Kql has "scan " or Kql has "sequence", "sequence logic", ""),
    iff(Kql has "dcount", "dcount", ""),
    iff(Kql has "take 2000" or Kql has "limit 2000", "take 2000", ""),
    iff(Kql has "join kind", "join", ""),
    iff(Kql has "union", "union", ""),
    iff(Kql has "graph-match" or Kql has "make-graph", "graph", ""),
    iff(Kql has "parse_json" or Kql has "todynamic", "json parsing", ""),
    iff(Kql has "ipv4_is_private" or Kql has "ipv4_is_in_range", "ip functions", ""),
    iff(Kql has "dynamic([])", "empty allowlist", ""),
    iff(Kql matches regex @"let\s+Approved\w*", "approved list", ""),
    iff(Kql has "bin(", "bin()", ""),
    iff(Kql has "prev(" or Kql has "next(", "prev/next", ""),
    iff(Kql has "hint." , "query hints", ""))
| mv-expand Feature = F to typeof(string)
| where isnotempty(Feature)
| summarize Queries = dcount(tostring(R.Id)) by Agent = AccountDisplayName, Feature
| order by Agent asc, Queries desc
```

```text
Agent                        | Feature          | Queries
-----------------------------|------------------|--------
Attack Investigation Agent   | json parsing     | 38
Attack Investigation Agent   | union            | 20
Detection Authoring Agent    | ingestion_time() | 188
Detection Authoring Agent    | empty allowlist  | 169
Detection Authoring Agent    | percentile       | 151
Detection Authoring Agent    | approved list    | 77
Posture Prioritization Agent | join             | 74
Posture Prioritization Agent | materialize()    | 63
Posture Prioritization Agent | set options      | 43
Posture Prioritization Agent | comments         | 24
```

The Detection Authoring Agent used `ingestion_time()` in 188 queries, an empty allowlist in 169, and `percentile` in 151. That combination is how I found its backtesting pattern. `set options` and `materialize()` point to the Posture Prioritization Agent's large exposure graph queries.

## 🛡️ Case study - how the Detection Authoring Agent hunted for NemesIIS

NemesIIS is this month's hot topic: an ASP.NET/IIS remote code execution flaw (CVE-2026-142748) under mass exploitation in December ([The Hacker News](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)). Because the agents' KQL is in the audit log, I can see how the Detection Authoring Agent approached it. This query pulls every agent hunt that touches the topic, by terms such as the IIS worker process, the IIS log table, ASP.NET compiled assemblies, and Defender threat names. It also reads the agent's own comments and labels each query as exploration, detection form, or backtest:

```kql
// topic terms: here NemesIIS and IIS web server compromise
let terms = dynamic(["IISNemes", "IISMemLeak", "IISAuthBypass", "w3wp.exe", "W3CIISLog", "App_Web_", "AsrWebShellOnServerAudited"]);
CloudAppEvents
| where Timestamp > ago(30d)
| where ActionType == "SentinelAIToolRunCompleted"
| extend R = RawEventData
| where tostring(R.ToolName) == "RunAdvancedHuntingQuery"
| where tostring(R.UserId) startswith "SecurityCopilotAgentUser-"
| extend Kql = tostring(parse_json(tostring(R.InputParameters)).kqlQuery)
| where Kql has_any (terms)
// the Detection Authoring Agent states its intent in comments: // Question: ... Consequence: ...
| extend Question = extract(@"//\s*Question:\s*([^\r\n]+)", 1, Kql),
    Mode = case(Kql has "ingestion_time() > ago(1h)" or Kql has "ingestion_time()>ago(1h)", "detection (1h)",
        Kql has "_bucketHits", "backtest (14d)", "exploration")
| summarize Runs = count(), FirstRun = min(Timestamp), LastRun = max(Timestamp), Modes = make_set(Mode),
    Question = take_any(Question), SampleKql = take_any(Kql)
    by Agent = AccountDisplayName, Preview = substring(replace_regex(Kql, @"\s+", " "), 0, 90)
| order by FirstRun asc
```

```text
FirstRun            | Runs | Modes                         | Question or preview
--------------------|------|-------------------------------|--------------------------------------------------------------------------------
2026-12-16 12:54:45 | 1    | exploration                   | Q: Is request-shape telemetry present? Consequence: confirm compound probing/b…
2026-12-16 12:55:28 | 1    | exploration                   | Q: Does worker-associated web fanout justify a 50-destination default? Consequ…
2026-12-16 12:55:33 | 1    | exploration                   | Q: How prevalent are broad encoded/traversal requests? Consequence: retain com…
2026-12-16 13:18:57 | 4    | detection (1h),backtest (14d) | let FollowWindow = 10s; let BenignChildren = dynamic(["vbc.exe","csc.exe","cvt…
2026-12-16 13:37:00 | 1    | detection (1h)                | let ApprovedTestDevices=dynamic([]);DeviceEvents ¦ where ingestion_time()>ago(…
2026-12-16 13:38:07 | 1    | detection (1h)                | let MinRequests=5;let MinPaths=3;let ProbeWindow=10m;let ApprovedClients=dynam…
2026-12-16 13:51:12 | 2    | backtest (14d)                | let ApprovedAccounts=dynamic([]); DeviceEvents ¦ where Timestamp > ago(14d) ¦ …
2026-12-16 13:52:03 | 2    | backtest (14d)                | let MinRequests=5; let MinPaths=3; let ProbeWindow=10m; let ApprovedClients=dy…
```

The afternoon session on December 16 ran 96 IIS-related hunting queries in 65 minutes, and it reads like a detection engineer's notebook:

- **It checks the telemetry before it trusts an idea.** Exploration queries carry a stated question and what the answer changes, such as `// Question: How prevalent are broad encoded/traversal requests? Consequence: retain compound/repetition predicates rather than treat broad OR as alertable.`
- **It covers the attack chain, not one indicator.** The drafts cover IIS request probing with double URL decoding for path traversal, web shell ASR events from `w3wp.exe`, writes into web roots (`inetpub`, `OfficeWebApps`), discovery command bursts and Defender exclusions (`Add-MpPreference`) from the worker process, scheduled tasks, outbound fan-out, and antivirus detections named `IISNemes`, `IISMemLeak`, and `IISAuthBypass`.
- **Every draft runs twice.** Once in its detection form over the last hour of `ingestion_time()`, once as a 14-day backtest in one-hour buckets, then again in detection form after tuning.

The draft I learned the most from ties a process spawned by `w3wp.exe` to ASP.NET dynamic compilation: a `vbc.exe` compile or an `App_Web_*.dll` load in the same worker, followed within ten seconds by a child process that is not part of the normal compile chain:

```kql
let FollowWindow = 10s;
let BenignChildren = dynamic(["vbc.exe","csc.exe","cvtres.exe","conhost.exe"]);
let Compiler = DeviceProcessEvents
| where ingestion_time() > ago(1h)
| where ActionType == "ProcessCreated" and FileName =~ "vbc.exe"
| where InitiatingProcessFileName =~ "w3wp.exe"
| project DeviceId, WorkerId = InitiatingProcessId, WorkerTime = InitiatingProcessCreationTime, AnchorTime = Timestamp, Anchor = FileName;
let Assembly = DeviceImageLoadEvents
| where ingestion_time() > ago(1h)
| where ActionType == "ImageLoaded"
| where InitiatingProcessFileName =~ "w3wp.exe"
| where FileName startswith "App_Web_" and FileName endswith ".dll"
| project DeviceId, WorkerId = InitiatingProcessId, WorkerTime = InitiatingProcessCreationTime, AnchorTime = Timestamp, Anchor = FileName;
let Anchors = union Compiler, Assembly
| where isnotempty(DeviceId) and WorkerId > 0 and isnotnull(WorkerTime)
| where AnchorTime >= WorkerTime;
DeviceProcessEvents
| where ingestion_time() > ago(1h)
| where ActionType == "ProcessCreated"
| where InitiatingProcessFileName =~ "w3wp.exe"
| where not (FileName in~ (BenignChildren))
| extend WorkerId = InitiatingProcessId, WorkerTime = InitiatingProcessCreationTime
| join kind=inner Anchors on DeviceId, WorkerId, WorkerTime
| where Timestamp between (AnchorTime .. AnchorTime + FollowWindow)
| summarize arg_max(Timestamp, ReportId, DeviceName, FileName, ProcessCommandLine, AnchorTime, Anchor) by DeviceId, WorkerId, WorkerTime
```

### From the hunts back to the session

The tool run records do not say which Perception session a query belonged to. `CloudAppEvents` has a second set of records that helps: Agent 365 logs `InvokeAgent` when an agent is called and `ExecuteToolBySDK` when it uses a tool, both with the session ID in `SessionIdentity`. The `InvokeAgent` records alone already show who started a session and which agents it called, in order of first call:

```kql
CloudAppEvents
| where Timestamp > ago(30d)
| where ActionType == "InvokeAgent"
| where RawEventData has "PerceptionPlatform"
| extend S = RawEventData
| where tostring(S.ChannelName) == "PerceptionPlatform"
| extend SessionId = tostring(S.SessionIdentity), User = tostring(S.UserId),
    Target = replace_string(tostring(S.TargetAgentName), "Global.Microsoft.Defender.", "")
// only the first call of a session names the user who started it
| summarize FirstCall = min(Timestamp), StartedBy = take_anyif(User, User != "N/A") by SessionId, Target
| order by SessionId asc, FirstCall asc
| summarize SessionStart = min(FirstCall), StartedBy = max(StartedBy), AgentChain = strcat_array(make_list(Target), " > ") by SessionId
| project SessionStart, SessionId, StartedBy, AgentChain
| order by SessionStart asc
```

```text
SessionStart        | SessionId   | StartedBy            | AgentChain
--------------------|-------------|----------------------|--------------------------------------------------------------------------------------------------------
2026-12-04 11:25:11 | <session-a> | john.doe@contoso.com | MainAgent > InvestigationAgent
2026-12-16 12:31:52 | <session-b> | john.doe@contoso.com | MainAgent > ThreatIntelligenceAgent > ReconAgent > DetectionAuthoringAgent > PosturePrioritizationAgent
2026-12-16 12:37:00 | <session-c> | john.doe@contoso.com | MainAgent > TriageAgent
2026-12-17 12:43:06 | <session-d> | john.doe@contoso.com | MainAgent > WebAppRedAgent > DefenderActionAgent
```

The second row is the NemesIIS session: threat intelligence first, then recon, detection authoring, and posture. To link the hunts to it, I match each query to a hunting call by the same agent at the same time. In my tenant, 722 of 761 agent hunts matched exactly one session, including every hunt by the Detection Authoring Agent.

> The [query pack](https://github.com/pisinger/hunting/blob/main/perception-agent-hunting.md#link-agent-hunts-on-a-topic-to-their-session) has the full query that links hunts to sessions, and a version of the agent chain query that adds the playbook ID and inputs for sessions started through the MCP server.
{: .prompt-tip}

## 📡 What the agents touch beyond the hunting tool

The tool run records left one question open: do they cover everything an agent reads? Matching both IDs of every agent against `GraphAPIAuditEvents`, the rest of `CloudAppEvents`, service principal sign-ins, and `CloudAuditEvents` for Azure answered it. They don't. The excerpt shows the shape of the query; the [query pack](https://github.com/pisinger/hunting/blob/main/perception-agent-hunting.md) has the full version with time windows and path normalization. It labels which of the two identities acted and skips expected noise, such as the agents' model turns (`CopilotInteraction`) and Purview search and authorization records.

```kql
// truncated - full query in the query pack
// agents = both identities of every agent from IdentityInfo: the agent user (Defender URBAC) and the agent identity (Graph, Azure)
let agents = IdentityInfo | where AccountDisplayName in (agentNames) | ...;
union
(
    GraphAPIAuditEvents   // agent users call Graph as AccountObjectId, agent identities as ServicePrincipalId
    | extend AccountObjectId = iff(isnotempty(AccountObjectId), AccountObjectId, ServicePrincipalId)
    | where AccountObjectId in ((agents | project AccountObjectId))
    | summarize Calls = count() by AccountObjectId, Source = "GraphAPIAuditEvents", Activity = strcat(RequestMethod, " ", Path)
),
(
    CloudAppEvents        // unified audit log, minus model turns, Purview search, and tool runs
    | where AccountObjectId in ((agents | project AccountObjectId))
    | summarize Calls = count() by AccountObjectId, Source = "CloudAppEvents", Activity = ActionType
),
(
    EntraIdSpnSignInEvents   // agent identity sign-ins; the object ID shows up as ApplicationId
    | where ApplicationId in ((agents | project AccountObjectId))
    | summarize Calls = count() by AccountObjectId = ApplicationId, Source = "EntraIdSpnSignInEvents", Activity = strcat("sign-in: ", ResourceDisplayName)
),
(
    CloudAuditEvents      // Azure control plane writes and actions, plus secret-returning list* actions
    | where Account in ((agents | project AccountObjectId))
    | summarize Calls = count() by AccountObjectId = Account, Source = "CloudAuditEvents", Activity = OperationName
)
| join kind=inner agents on AccountObjectId
| project Agent, Identity, Source, Activity, Calls
```

```text
Agent                                    | Identity       | Source                 | Activity                                                             | Calls
-----------------------------------------|----------------|------------------------|----------------------------------------------------------------------|------
Attack Investigation Agent               | agent user     | CloudAppEvents         | SentinelAIToolRunCompleted                                           | 312
Attack Investigation Agent               | agent user     | GraphAPIAuditEvents    | POST /v1.0/security/runHuntingQuery                                  | 234
Attack Investigation Agent               | agent user     | GraphAPIAuditEvents    | GET /v1.0/security/alerts_v2/<id>                                    | 173
Attack Investigation Agent               | agent user     | GraphAPIAuditEvents    | GET /v1.0/security/incidents/<id>                                    | 168
Detection Authoring Agent                | agent user     | CloudAppEvents         | SentinelAIToolRunCompleted                                           | 503
Detection Authoring Agent                | agent user     | GraphAPIAuditEvents    | POST /v1.0/security/runHuntingQuery                                  | 458
Detection Authoring Agent                | agent user     | GraphAPIAuditEvents    | GET /beta/security/getHuntingSchema                                  | 36
Phishing Triage Agent (Security Copilot) | agent user     | GraphAPIAuditEvents    | GET /v1.0/users/<id>                                                 | 51331
Phishing Triage Agent (Security Copilot) | agent user     | CloudAppEvents         | AddTagsToIncident                                                    | 6
Phishing Triage Agent (Security Copilot) | agent user     | CloudAppEvents         | AdminMailAccess                                                      | 2
Recon Agent                              | agent identity | GraphAPIAuditEvents    | GET /v1.0/reports/authenticationMethods/userRegistrationDetails/<id> | 181
Recon Agent                              | agent identity | GraphAPIAuditEvents    | GET /v1.0/directoryRoles(<id>)/members                               | 60
Recon Agent                              | agent identity | GraphAPIAuditEvents    | GET /v1.0/roleManagement/directory/roleDefinitions/<id>              | 56
Recon Agent                              | agent identity | GraphAPIAuditEvents    | GET /v1.0/identity/conditionalAccess/policies                        | 6
Recon Agent                              | agent identity | EntraIdSpnSignInEvents | sign-in: Azure Resource Manager                                      | 8
Recon Agent                              | agent identity | EntraIdSpnSignInEvents | sign-in: Microsoft Authorization Service Dataplane                   | 5
```

What stood out:

- **Graph records more hunting calls than the tool layer.** The Attack Investigation Agent has 234 `runHuntingQuery` calls in Graph against 189 completed tool runs. I don't know what accounts for the difference, so I count the Graph calls as the upper bound. The Graph call is the same one you see when you use the Defender triage MCP yourself, only for the agent it comes with a tool run record that holds the KQL.
- **Some reads bypass the hunting tool entirely.** The Attack Investigation Agent reads incidents and alerts directly through `security/incidents` and `security/alerts_v2`, and the Detection Authoring Agent pulls the hunting schema through `getHuntingSchema`.
- **Large numbers need a second look.** Agents are taken from `IdentityInfo`, so the Security Copilot and Purview agents show up too. The Triage Agent I enabled in Perception appears under the agent user `Phishing Triage Agent (Security Copilot)`, with over 50,000 Graph `users` calls in 30 days. That looked like broad directory access until I checked the targets: almost all of them read the agent's own user object (`$select=id,displayName,mail,userPrincipalName,department,…`). The same identity runs around 13 Security Copilot threads every 10 minutes, around the clock since it was enabled, while there were three user-reported email alerts in the same period. Its actual triage work is a short burst: a mail preview through `AdminMailAccess` (`GetMailPreviewUrl`), threat intelligence reputation and WHOIS lookups, and an `Agent` tag on the incident.

> The Triage Agent in Perception goes by three names: **Phishing Triage Agent (Security Copilot)** for its agent user in the audit records, **TriageAgent** for its agent identity, and **Global.Microsoft.Defender.TriageAgent** in `AgentsInfo`, at least in my setup, where Security Copilot was already in use. I have not verified whether the name is different in environments that never used Security Copilot. Filter on the object IDs of its agent user and agent identity rather than the display name if you want a stable match.
{: .prompt-info}

### Recon Agent - Entra inventory and Azure visibility

The Recon Agent works only under its agent identity. It has no tool runs and nothing under its agent user, which first made me conclude it had never run. Under its agent identity, it made 337 Graph calls on one day, almost all within 13 minutes: MFA registration details for users (`reports/authenticationMethods/userRegistrationDetails`), the members of every directory role, role definitions and assignments, Conditional Access policies, security defaults, the authorization policy, sign-in logs, and group memberships. That is an Entra posture inventory.

In my tenant, I had assigned the Azure roles with the permission assignment script, so it also has Azure subscription access, and its agent identity signed in to Azure Resource Manager eight times on three days (December 3, 15, and 16), while its Graph calls appear only on December 16. What it read there is not recorded anywhere I could find: nothing in `CloudAuditEvents` in 30 days and nothing in `AzureActivity` in 60 days, under its object ID or app ID. The Activity log behind both tables [doesn't typically capture read operations](https://learn.microsoft.com/azure/azure-monitor/fundamentals/activity-log). Sensitive `list*` actions are the exception: they land in `CloudAuditEvents` as `CloudAuditEventGet`, for example `listKeys` on storage, Cognitive Services, and function apps, or `listCallbackUrl` on Logic Apps. The Recon Agent had none of those on its sign-in days, so a read-only recon of subscriptions leaves only the sign-in.

The Defender portal shows this banner for the agent:

> "The Recon Agent requires access to Azure subscriptions and Microsoft Graph API to run successfully. If you haven't configured these permissions, additional setup may be required."
{: .prompt-info}

The permissions behind it are read-only and match the job: mapping attack paths means seeing identities, roles, and how Azure resources are configured. So the portal list (below) covers Entra objects plus resource configuration such as Key Vault, App Service, SQL, and managed identities. For auditing, keep in mind that these reads don't create Activity log entries. The documented Azure roles are all reader roles without `list*` actions, so nothing is expected in `CloudAuditEvents` either. The one place a trace could appear is Log Analytics: with `Log Analytics Reader`, the agent may query workspaces, and those queries are recorded in `LAQueryLogs` only if [query auditing](https://learn.microsoft.com/azure/azure-monitor/logs/query-audit) is enabled through a diagnostic setting on the workspace.

The [Recon Agent setup guide](https://learn.microsoft.com/security/agentic-security/recon-agent-setup#agent-permissions) documents the grants behind the list below, and its [permission assignment script](https://learn.microsoft.com/security/agentic-security/recon-agent-setup#permission-assignment-script) assigns exactly these: the Microsoft Graph application permissions `User.Read.All`, `Organization.Read.All`, `GroupMember.Read.All`, `Application.Read.All`, `DelegatedPermissionGrant.Read.All`, `Policy.Read.All`, `RoleManagement.Read.Directory`, and `AuditLog.Read.All`, plus the Azure roles `Reader`, `Key Vault Reader`, `Log Analytics Reader`, and `Security Reader` on each target subscription. The Azure roles are not part of the agent setup itself: if you don't run the script for a subscription, the Recon Agent can't see it, and the Azure half of the list below doesn't apply. The guide also confirms the identity split: the Recon Agent uses an agent identity, because agent user identities don't support its read-only operations. Keep that in mind when you grant or review access: the agent user is for Defender URBAC, while Graph and Azure permissions go to the agent identity.

<details markdown="1">
<summary>Recon Agent permissions as listed in the Defender portal (51)</summary>

**Microsoft Graph (Entra)**

- Read basic properties of Microsoft Entra application registrations.
- Read Microsoft Entra Conditional Access policies.
- Read the groups and other directory objects that devices belong to.
- Read the members of Microsoft Entra directory roles.
- Read basic properties of Microsoft Entra directory roles.
- Read the members of Microsoft Entra groups.
- Read the owners of Microsoft Entra groups.
- Read basic properties of Microsoft Entra groups.
- Read delegated permission grants for applications.
- Read basic properties of the Microsoft Entra organization.
- Read Microsoft Entra role assignments.
- Read Microsoft Entra role definitions and their permissions.
- Read application-role assignments for service principals.
- Read authentication properties of service principals.
- Read the groups and directory roles that service principals belong to.
- Read basic properties of Microsoft Entra service principals.
- Read Microsoft Entra sign-in reports.
- Read the groups and directory roles that users belong to.
- Read basic properties of Microsoft Entra users.

**Azure**

- Read Azure subscription properties.
- Read Azure resource groups in a subscription.
- Read Azure resource metadata and query resource inventory.
- Read Azure security posture information.
- Read Azure role assignments.
- Read Azure Storage account properties.
- Read Azure Blob Storage container properties.
- Read public IP address properties.
- Read network security groups and their rules.
- Read network interface properties.
- Read Azure DNS zone properties.
- Read CNAME records in Azure DNS zones.
- Read Azure virtual machine properties.
- Read virtual machine extension properties.
- Read Azure App Service web app properties.
- Read Azure App Service web app configuration.
- Read sensitive Azure App Service settings, including publishing credentials, application settings, and connection strings.
- Read Azure Kubernetes Service managed cluster properties.
- Read Azure Key Vault properties.
- Read Key Vault secret metadata, not secret values.
- Read Key Vault key properties and public key information.
- Read Key Vault certificate properties and public certificate information.
- Read Azure Container Registry properties.
- Read Azure SQL server properties.
- Read Azure SQL server firewall rules.
- Read Azure Cosmos DB account properties.
- Read Azure Automation account properties.
- Read Log Analytics workspace properties.
- Query data stored in Log Analytics workspaces.
- Search data stored in Log Analytics workspaces.
- Read user-assigned managed identity properties.
- Read managed identity federated credential configuration, such as issuer, subject, and audiences.

</details>

> Across all agents, the picture is the same: `CloudAppEvents` gives you the KQL an agent runs under its agent user, `GraphAPIAuditEvents` gives you the Graph calls under both identities, and for Azure you mostly get sign-ins.
{: .prompt-tip}

## ⚠️ Limitations and open questions

- **Small sample.** All counts cover the 30-day lookback of the queries, with agents active on only a few of those days. They show what the records contain, not what a production workload looks like.
- **No incident or session ID in the tool run records.** The session can be recovered through the Agent 365 records, as shown in the NemesIIS case study, but that is a match on agent and time, not on a shared ID, and it can be ambiguous when the same agent hunts in parallel sessions. Linking a query to an incident remains a time-window or content correlation. I would like to see both IDs in these records.
- **Table extraction is a heuristic.** It worked cleanly on the queries I collected, but unusual query layouts can still produce a column name or miss a table.
- **Azure reads show up only as sign-ins.** Plain reads by an agent identity are not in the Activity log, so the Azure Resource Manager sign-in is all you get (see the Recon Agent above). Those sign-ins are in `EntraIdSpnSignInEvents`, with the agent identity's object ID in `ApplicationId`.
- **Graph shows calls, not content.** `GraphAPIAuditEvents` shows which endpoints an agent called, not the query text or the data returned.
- **Your own triage MCP use is not audited the same way.** Advanced Hunting queries you run through the Defender triage MCP appear only as `security/runHuntingQuery` in `GraphAPIAuditEvents`, without the KQL. Only the Perception agents' calls and `query_lake` runs carry the query text.

## 📝 Conclusion

Perception agents are not a black box to the organization that runs them, and that surprised me. I expected full KQL only from Sentinel data lake exploration, yet every Advanced Hunting query they send through the Defender triage tools is in the unified audit log with its full KQL, unlike the same tool used from your own MCP client, and `GraphAPIAuditEvents` fills in the calls that go around it. Together, they answer what each agent queried, which tables it uses, and how it writes its queries. Search for both identities of an agent, its agent user and its agent identity, or you see only half of it. For Azure, plain reads by an agent with subscription access leave only a sign-in.

The part I did not expect is how much there is to learn. The Detection Authoring Agent backtests its drafts against alert volume, and the Posture Prioritization Agent shows its weights. For now, reading their queries is part of how I review what an agent concluded, and a good source of ideas for my own hunting.
