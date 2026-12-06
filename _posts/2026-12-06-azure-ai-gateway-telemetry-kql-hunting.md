---
title: Azure AI Gateway - Agent Hunting - MCP Tool Calls, Tokens, Cost
author: pit
date: 2026-12-06
categories: [blogging, tutorial]
tags: [azure, ai-gateway, kql, sentinel, application-insights, opentelemetry, mcp, foundry, threat-hunting, agent-365]
render_with_liquid: false
---

In the [previous post](/posts/foundry-agent-mcp-tools-azure-ai-gateway-agent-365/) I put Azure AI Gateway in front of my phishing triage agent's MCP server, routed its model calls through it and governed the tools from the M365 admin center. This follow-up is about the other side of that setup: where the telemetry lands, what a complete run looks like from agent to gateway to function, what the model calls cost, and why the caller's IP still does not show up.

Getting agent and tool traffic into Sentinel and Defender from one place - with each agent recognizable by name and every run traceable from model call to tool call - was a big reason I wanted a central gateway. The full-trace query is the part I was most interested in, so I’m keeping it here in the post. 

> The supporting KQL for individual tool, failure, cost and content hunts is in [ai-gateway-agent-hunting.md](https://github.com/pisinger/scripts-lib/blob/main/agentic/ai-gateway-agent-hunting.md).
{: .prompt-tip}

## 🧵 Agent Runs, End to End

This is the view I was after: what an agent run actually did, across every table it touches, without having to know which function, gateway or app it went through. All of them carry the same trace ID (`OperationId` in the `App*` tables and `TraceId` in the `OTel*` tables), so that ID pulls the run together.

Choose a run by setting `agentName`, pin a specific trace with `traceIdOverride`, or widen the result with `runCount`. Set `showAll` to include gateway phases, policies and backend log lines.

**Where to run it:** in the Log Analytics workspace linked to the Application Insights resource receiving gateway telemetry. Application Insights Logs uses view names and won't recognize workspace tables such as `OTelSpans`. From Sentinel, prefix tables with `workspace("<linked-workspace-name>").` when querying another workspace. The time range must include the runs.

```kql
// what agent runs did, across every table they touch - no resource names needed
let agentName = "";              // empty = any agent; or e.g. "ps-phishing-triage"
let traceIdOverride = "";        // a TraceId/OperationId pins one run and wins over agentName
let runCount = 1;                // how many of the latest runs to show
let showAll = false;             // true adds every gateway phase/policy record and all backend log lines
let agentRows = AppDependencies | where isnotempty(Properties["gen_ai.agent.name"]);
let agents = agentRows
    | summarize Agent = take_any(tostring(Properties["gen_ai.agent.name"])),
                Version = take_any(tostring(Properties["gen_ai.agent.version"])),
                AgentRole = take_any(AppRoleName) by TraceId = OperationId;
let latestRuns = agentRows
    | where Name startswith "invoke_agent"
    | where isempty(agentName) or tostring(Properties["gen_ai.agent.name"]) == agentName
    | top runCount by TimeGenerated desc
    | project OperationId;
let run = union (print OperationId = traceIdOverride | where isnotempty(traceIdOverride)),
                (latestRuns | where isempty(traceIdOverride));
let agentRoles = agents | where TraceId in (run) | distinct AgentRole;
union isfuzzy=true
    // agent: invoke, model chats, tool executions, tokens
    (agentRows
        | where OperationId in (run)
        | project TimeGenerated, TraceId = OperationId, Role = AppRoleName, Hop = "agent 🤖", Table = "AppDependencies", Step = Name,
                  Detail = coalesce(tostring(Properties["gen_ai.tool.name"]), tostring(Properties["gen_ai.response.model"])),
                  Status = iff(ResultCode == "0", "", ResultCode), DurationMs,
                  Extra = iff(isnotempty(Properties["gen_ai.usage.input_tokens"]),
                              strcat("tokens in/out ", tostring(Properties["gen_ai.usage.input_tokens"]), "/", tostring(Properties["gen_ai.usage.output_tokens"])), "")),
    // agent: which content was captured (flags only, never the content)
    (AppGenAIContent
        | where TraceId in (run)
        | project TimeGenerated, TraceId, Role = RoleName, Hop = "agent 🤖", Table = "AppGenAIContent",
                  Step = strcat("content ", tostring(Attributes["gen_ai.operation.name"])),
                  Detail = coalesce(tostring(Attributes["gen_ai.tool.name"]), ModelName), Status = "", DurationMs = real(null),
                  Extra = trim(" ", replace_regex(strcat_array(pack_array(
                        iff(isnotempty(InputMessages), "prompt", ""), iff(isnotempty(OutputMessages), "response", ""),
                        iff(isnotempty(ToolCallArguments), "tool-args", ""), iff(isnotempty(ToolCallResult), "tool-result", "")), " "), @" {2,}", " "))),
    // gateway (and any other OTLP source): model calls and tool calls, everything with showAll
    (OTelSpans
        | where TraceId in (run)
        | extend Op = tostring(Attributes["gen_ai.operation.name"]), Mcp = tostring(Attributes["mcp.method.name"])
        | where showAll or Kind == "Client" and (Op == "chat" or Mcp == "tools/call")
        | project TimeGenerated, TraceId, Role = RoleName, Hop = iff(RoleName endswith "apim-gateway", "gateway", "otel"), Table = "OTelSpans", Step = Name,
                  Detail = coalesce(tostring(Attributes["azure.ai_gateway.routing.backend"]), tostring(Attributes["gen_ai.tool.name"]),
                                    tostring(Attributes["azure.ai_gateway.policy.type"]), tostring(Attributes["azure.ai_gateway.phase"])),
                  Status = coalesce(tostring(Attributes["error.type"]), iff(ResultCode == "0", "", ResultCode)), DurationMs, Extra = ""),
    // gateway log records: status, denials, cost, consumer, caller
    (OTelLogs
        | where TraceId in (run)
        | project TimeGenerated, TraceId, Role = RoleName, Hop = iff(RoleName endswith "apim-gateway", "gateway", "otel"), Table = "OTelLogs",
                  Step = strcat("log ", tostring(Attributes["gen_ai.operation.name"])),
                  Detail = coalesce(tostring(Attributes["gen_ai.tool.name"]), tostring(Attributes["gen_ai.request.model"])),
                  Status = coalesce(tostring(Attributes["azure.ai_gateway.denial.code"]), tostring(Attributes["http.response.status_code"])),
                  DurationMs = real(null),
                  Extra = trim(" ", replace_regex(strcat_array(pack_array(
                        iff(isnotempty(Attributes["azure.ai_gateway.client.token.cost"]), strcat("cost ", tostring(Attributes["azure.ai_gateway.client.token.cost"]), " ", tostring(Attributes["azure.ai_gateway.currency"])), ""),
                        iff(isnotempty(Attributes["azure.ai_gateway.api_key_id"]), strcat("key ", tostring(Attributes["azure.ai_gateway.api_key_id"])), ""),
                        iff(isnotempty(Attributes["azure.ai_gateway.identity.claims.azp"]), strcat("azp ", substring(tostring(Attributes["azure.ai_gateway.identity.claims.azp"]), 0, 8)), "")), " "), @" {2,}", " "))),
    (OTelEvents
        | where TraceId in (run)
        | project TimeGenerated, TraceId, Role = RoleName, Hop = iff(RoleName endswith "apim-gateway", "gateway", "otel"), Table = "OTelEvents",
                  Step = Name, Detail = ExceptionType, Status = "exception", DurationMs = real(null), Extra = ExceptionMessage),
    // backend: every other component in the run - Function, Container App, App Service, …
    (AppRequests
        | where OperationId in (run) and AppRoleName !in (agentRoles)
        | project TimeGenerated, TraceId = OperationId, Role = AppRoleName, Hop = "backend 🔧", Table = "AppRequests", Step = Name, Detail = "",
                  Status = ResultCode, DurationMs, Extra = strcat("client ", ClientIP)),
    (AppDependencies
        | where OperationId in (run) and AppRoleName !in (agentRoles) and isempty(Properties["gen_ai.agent.name"])
        | project TimeGenerated, TraceId = OperationId, Role = AppRoleName, Hop = "downstream 🌐", Table = "AppDependencies",
                  Step = strcat(Type, " ", Target), Detail = Name, Status = ResultCode, DurationMs, Extra = ""),
    (AppExceptions
        | where OperationId in (run) and AppRoleName !in (agentRoles)
        | project TimeGenerated, TraceId = OperationId, Role = AppRoleName, Hop = "backend 🔧", Table = "AppExceptions",
                  Step = ProblemId, Detail = ExceptionType, Status = "exception", DurationMs = real(null), Extra = OuterMessage),
    // downstream: HTTP calls the backend only logged as log lines (e.g. Python/httpx in Functions)
    (AppTraces
        | where OperationId in (run) and AppRoleName !in (agentRoles)
        | where showAll or Message startswith "HTTP Request:"
        | extend Url = extract(@"https://\S+", 0, Message)
        | project TimeGenerated, TraceId = OperationId, Role = AppRoleName, Hop = iff(isnotempty(Url), "downstream 🌐", "backend 🔧"), Table = "AppTraces",
                  Step = iff(isnotempty(Url), strcat(extract(@"HTTP Request: (\w+)", 1, Message), " ", tostring(parse_url(Url).Host)), substring(Message, 0, 60)),
                  Detail = iff(isnotempty(Url), tostring(split(tostring(parse_url(Url).Path), "?")[0]), ""),
                  Status = extract(@"HTTP/[\d.]+ (\d{3})", 1, Message), DurationMs = real(null), Extra = "")
| join kind=leftouter (agents | project TraceId, Agent, Version) on TraceId    // agent name and version on every row
| extend Status = case(
        Status matches regex @"^2\d\d$" or Status in~ ("OK", "Succeeded", "True"), strcat("✅ ", Status),
        isnotempty(Status), strcat("⛔ ", Status),     // 4xx/5xx, denial codes, error types, exceptions
        "")
| extend HopOrder = case(Hop == "agent 🤖", 1, Hop in ("gateway", "otel"), 2, Hop == "backend 🔧", 3, 4)   // layer order for equal timestamps
| order by TraceId, TimeGenerated asc, HopOrder asc
| project TimeGenerated, Agent, Version, TraceId, Hop, Role, Table, Step, Detail, Status, DurationMs = round(DurationMs, 0), Extra
```

For this example, one Foundry prompt agent, one AI Gateway and one Azure Function MCP server all send telemetry to the same Application Insights resource. The default filters show model and tool calls; set `showAll` to `true` to include gateway phases, policies and backend log lines. You can select the latest run for an agent or pin a specific trace ID.

The query combines these parts of the run:

| Hop | Table | What it contributes |
| --- | --- | --- |
| Agent | `AppDependencies` | Agent name/version, model calls, tool calls and tokens when available |
| Agent content | `AppGenAIContent` | Presence flags for prompt, response, tool arguments and results |
| Gateway | `OTelSpans` | Model and tool calls; optionally policy and phase spans |
| Gateway | `OTelLogs` | Request outcome, denial, estimated cost, key and caller claims |
| Gateway | `OTelEvents` | Exceptions |
| MCP backend | `AppRequests`, `AppExceptions` | Tool execution and backend failures |
| Downstream | `AppDependencies`, `AppTraces` | Outgoing requests recorded as dependencies or log lines |

### Sample output: one run, all in one place

```text
TimeGenerated | Agent              | Hop           | Role           | Table           | Step                           | Detail                         | Status | DurationMs | Extra
--------------|--------------------|---------------|----------------|-----------------|--------------------------------|--------------------------------|--------|------------|---------------------------------
09:05:23      | ps-phishing-triage | agent 🤖      | responsesapi   | AppDependencies | invoke_agent                   | gpt-5-6-luna                   |        |      25709 |
09:05:23      | ps-phishing-triage | agent 🤖      | responsesapi   | AppGenAIContent | content invoke_agent           | gpt-5-6-luna                   |        |            | prompt response
09:05:23      | ps-phishing-triage | gateway       | apim-gateway   | OTelSpans       | chat gpt-5.6-luna              | gpt-5-6-luna                   |        |       1762 |
09:05:25      | ps-phishing-triage | gateway       | apim-gateway   | OTelLogs        | log chat                       | gpt-5-6-luna                   | ✅ 200 |            | cost 0.00032134 USD azp 14b66384
09:05:25      | ps-phishing-triage | gateway       | apim-gateway   | OTelSpans       | tools/call investigate_email   | investigate_email              |        |       1794 |
09:05:26      | ps-phishing-triage | backend 🔧    | func-mcp-phish | AppRequests     | investigate_email              |                                | ✅ 200 |       1763 | client 192.168.0.1
09:05:26      | ps-phishing-triage | downstream 🌐 | func-mcp-phish | AppTraces       | GET graph.microsoft.com        | /v1.0/security/incidents/6836  | ✅ 200 |            |
09:05:26      | ps-phishing-triage | downstream 🌐 | func-mcp-phish | AppTraces       | POST graph.microsoft.com       | /v1.0/security/runHuntingQuery | ✅ 200 |            |
09:05:26      | ps-phishing-triage | downstream 🌐 | func-mcp-phish | AppTraces       | POST graph.microsoft.com       | /v1.0/security/runHuntingQuery | ✅ 200 |            |
09:05:27      | ps-phishing-triage | downstream 🌐 | func-mcp-phish | AppTraces       | POST graph.microsoft.com       | /v1.0/security/runHuntingQuery | ✅ 200 |            |
09:05:27      | ps-phishing-triage | gateway       | apim-gateway   | OTelLogs        | log execute_tool               | investigate_email              | ✅ 200 |            | key foundry-phishing-triage
09:05:27      | ps-phishing-triage | agent 🤖      | responsesapi   | AppDependencies | execute_tool investigate_email | investigate_email              |        |       3744 |
09:05:27      | ps-phishing-triage | agent 🤖      | responsesapi   | AppGenAIContent | content execute_tool           | investigate_email              |        |            | tool-result
09:05:27      | ps-phishing-triage | gateway       | apim-gateway   | OTelSpans       | chat gpt-5.6-luna              | gpt-5-6-luna                   |        |       4230 |
09:05:32      | ps-phishing-triage | gateway       | apim-gateway   | OTelLogs        | log chat                       | gpt-5-6-luna                   | ✅ 200 |            | cost 0.00060578 USD azp 14b66384
09:05:35      | ps-phishing-triage | gateway       | apim-gateway   | OTelSpans       | tools/call get_incident        | get_incident                   |        |        466 |
09:05:35      | ps-phishing-triage | backend 🔧    | func-mcp-phish | AppRequests     | get_incident                   |                                | ✅ 200 |        460 | client 192.168.0.1
09:05:36      | ps-phishing-triage | downstream 🌐 | func-mcp-phish | AppTraces       | GET graph.microsoft.com        | /v1.0/security/incidents/6836  | ✅ 200 |            |
09:05:36      | ps-phishing-triage | gateway       | apim-gateway   | OTelLogs        | log execute_tool               | get_incident                   | ✅ 200 |            | key foundry-phishing-triage
09:05:36      | ps-phishing-triage | agent 🤖      | responsesapi   | AppDependencies | execute_tool get_incident      | get_incident                   |        |       1112 |
09:05:36      | ps-phishing-triage | agent 🤖      | responsesapi   | AppGenAIContent | content execute_tool           | get_incident                   |        |            | tool-result
09:05:36      | ps-phishing-triage | gateway       | apim-gateway   | OTelSpans       | chat gpt-5.6-luna              | gpt-5-6-luna                   |        |       1908 |
09:05:37      | ps-phishing-triage | agent 🤖      | responsesapi   | AppGenAIContent | content execute_tool           | run_hunting_query              |        |            | tool-args tool-result
09:05:37      | ps-phishing-triage | agent 🤖      | responsesapi   | AppDependencies | execute_tool run_hunting_query | run_hunting_query              |        |       6460 |
09:05:38      | ps-phishing-triage | gateway       | apim-gateway   | OTelLogs        | log chat                       | gpt-5-6-luna                   | ✅ 200 |            | cost 0.00059974 USD azp 14b66384
09:05:41      | ps-phishing-triage | gateway       | apim-gateway   | OTelSpans       | tools/call run_hunting_query   | run_hunting_query              |        |        755 |
09:05:41      | ps-phishing-triage | backend 🔧    | func-mcp-phish | AppRequests     | run_hunting_query              |                                | ✅ 200 |        750 | client 192.168.0.1
09:05:42      | ps-phishing-triage | downstream 🌐 | func-mcp-phish | AppTraces       | POST graph.microsoft.com       | /v1.0/security/runHuntingQuery | ✅ 200 |            |
09:05:42      | ps-phishing-triage | gateway       | apim-gateway   | OTelLogs        | log execute_tool               | run_hunting_query              | ✅ 200 |            | key foundry-phishing-triage
09:05:42      | ps-phishing-triage | gateway       | apim-gateway   | OTelSpans       | chat gpt-5.6-luna              | gpt-5-6-luna                   |        |       6722 |
09:05:45      | ps-phishing-triage | agent 🤖      | responsesapi   | AppGenAIContent | content chat                   | gpt-5-6-luna                   |        |            | prompt response
09:05:45      | ps-phishing-triage | agent 🤖      | responsesapi   | AppDependencies | chat gpt-5-6-luna              | gpt-5-6-luna                   |        |       4239 |
09:05:49      | ps-phishing-triage | gateway       | apim-gateway   | OTelLogs        | log chat                       | gpt-5-6-luna                   | ✅ 200 |            | cost 0.00141582 USD azp 14b66384
```

Read top to bottom, the agent asks the model through the gateway, the model requests `investigate_email`, the gateway forwards it, and the function calls Graph before returning its result to the model. Two more tool calls follow. The function request, gateway span and agent tool execution can be followed together; the outgoing Graph calls appear as `AppTraces` in this Python function because its SDK logs them as lines rather than dependency spans. Gateway log records arrive after their spans because the log is written when the request completes.

The content rows show which parts of the run have captured prompts, responses or tool results without putting the content itself into this result. That distinction matters: a trace can be operationally useful while still carrying sensitive data elsewhere.

> This is the finding I wanted from the "one place" view: a tool call is not just a gateway record. The same trace has the agent deciding to call it, the gateway routing it, the function executing it, the downstream Graph activity and the result returning to the agent. I can move from a suspicious tool name to the exact backend request, then see the model calls and cost around it.
{: .prompt-tip}

The timing also tells a useful story. The function duration is close to the gateway client-span duration, so most of the time in these calls is spent in the function and downstream work. The separate gateway log arrives after the span and attaches the request outcome and consumer information after completion. For investigations, sort by time and trace ID; for latency analysis, compare the gateway and function rows for the same tool call.

The same query can show where a blocked tool call stopped. The agent records its attempted tool execution, but the gateway denies it and there is no function request or downstream row:

| Hop | Table | Step | Detail | Status |
| --- | --- | --- | --- | --- |
| gateway | `OTelLogs` | `execute_tool` | `list_reported_emails` | ⛔ `ToolNotAvailable` |
| agent 🤖 | `AppGenAIContent` | content `execute_tool` | `list_reported_emails` | tool result present |
| agent 🤖 | `AppDependencies` | `execute_tool list_reported_emails` | `list_reported_emails` | execution recorded |
| gateway | `OTelSpans` | `chat` | gpt-5.6-luna | model continues |
| backend 🔧 | `AppRequests` |  -  |  -  | no backend call |

> That absence is meaningful: the tool was blocked before it reached the Function. The agent can still continue the run and produce a final answer, so a completed agent run does not mean every requested tool executed.
{: .prompt-info}

### Adapting the query

- Set `agentName` to the Foundry agent name you want to inspect. Leave it empty to include any agent.
- Set `traceIdOverride` to a known trace ID to pin a specific run; it takes precedence over the agent filter.
- Set `runCount` to return several of the latest runs.
- Set `showAll` to `true` when diagnosing gateway phases, policy decisions or non-HTTP backend logs.

The query discovers the agent role from rows carrying `gen_ai.agent.name`; the remaining application roles in that trace are treated as backend components.
If your environment does not have every table shown here, `union isfuzzy=true` can let the query return rows from the tables that do exist.
That also means a missing table can be skipped, so confirm the linked workspace contains the gateway OTLP tables before treating a partial result as complete.

## 🗺️ Where the telemetry lands

> AI Gateway does not support diagnostic settings; telemetry goes through the gateway's **observability destination**. Mine points to the same Application Insights resource the function app uses, so gateway and function records land side by side. The gateway's role name is `[api-management]/apim-gateway`.
{: .prompt-info}

Application Insights is workspace-based. Its data is stored in the linked Log Analytics workspace, which may be a managed workspace Azure created for the component. The gateway sends OTLP, so its records land in `OTelSpans`, `OTelLogs`, and `OTelEvents`, not `AppDependencies` or `AppRequests`. In Application Insights, the `requests`, `dependencies`, and `traces` views combine both table families; in the workspace, the table name keeps them distinct.

The diagram shows where each stream lands and which parts a diagnostic setting can copy to Sentinel:

![Telemetry flow from Azure AI Gateway, the Foundry agent and MCP function through Application Insights to the linked workspace and Sentinel](/assets/img/posts/azure-ai-gateway-telemetry-kql-hunting/telemetry-tables.svg)
_From the source resource through Application Insights to its linked workspace. Diagnostic settings copy selected `App*` tables, but not the gateway's OTLP tables._

The names look deceptively similar between the Application Insights view and workspace table. This is the mapping I had to keep straight while building and troubleshooting the query:

| Application Insights view or field | Linked workspace table or field |
| --- | --- |
| Gateway `requests` and `dependencies` | `OTelSpans`, filtered by `Kind` |
| Gateway `traces` | `OTelLogs` |
| Gateway `exceptions` | `OTelEvents` |
| Foundry dependencies and Function requests | `AppDependencies`, `AppRequests` |
| `genAIContent` | `AppGenAIContent` |
| `customDimensions` | `Attributes` for OTLP; `Properties` for `App*` |
| `cloud_RoleName` | `RoleName` for OTLP; `AppRoleName` for `App*` |
| `operation_Id` | `TraceId` for OTLP; `OperationId` for `App*` |
| `timestamp`, `duration`, `client_IP` | `TimeGenerated`, `DurationMs`, `ClientIP` |

The trace ID is the useful invariant. Once I learned that the two table families name it differently, joining the Foundry spans to the gateway's OTLP telemetry became straightforward. The role fields answer which component wrote a row; the trace ID answers which run it belongs to.

This was the approximate one-day footprint in my lab:

| Source | Workspace tables | Records | What they contain |
| --- | --- | ---: | --- |
| AI Gateway | `OTelSpans` | 5,204 | MCP tool calls, model calls, policy and request phases |
| AI Gateway | `OTelLogs` | 140 | Request status, caller claims, cost and denials |
| AI Gateway | `OTelEvents` | 3 | Gateway exceptions |
| Foundry agent | `AppDependencies`, `AppGenAIContent` | 78 each | Agent/model/tool spans and captured content |
| Function MCP server | `AppRequests`, `AppTraces` | 124, 8,086 | Tool executions, function logs and downstream Graph calls |

There were also 115 `OTelResources` exporter metadata rows, 60 Foundry `AppMetrics` rows, and function metrics, performance counters and exceptions. Another 66 `AppTraces` rows had no application role because they were Kudu deployment logs. Those are easy to mistake for workload activity when using `union *`, so the role and table inventory query in the companion file is handy during initial setup.

The gateway's `tools/call` is represented twice: a server span for the inbound request and a client span for the backend call. Use `Kind == "Client"` for tool-call counts, so each execution counts once.

The practical wrinkle is getting those tables into Sentinel. An Application Insights diagnostic setting forwards many `App*` tables, but there are no categories for `OTelSpans`, `OTelLogs`, `OTelEvents` or `AppGenAIContent`. A Sentinel workspace fed only by that setting can therefore show the agent and function records while missing both the gateway and the dedicated content table. Use the linked workspace directly, make Sentinel the linked workspace, or query it cross-workspace. Forwarding data and retaining the original can also duplicate ingestion costs.

## 📡 What the gateway tells you

For MCP calls, the gateway emits a dependency span named for the tool, with attributes such as `mcp.method.name`, `gen_ai.operation.name`, `gen_ai.tool.name` and the backend ID. Gateway log records add request status, caller identity claims and estimated model cost. Model spans include routing backend and attempt, but no token usage. Foundry's agent dependencies carry agent name, version and token counts when available. Joining on the trace ID connects per-call gateway cost to an agent run; a run with agent tokens but no gateway model calls can reveal that the agent still called a model deployment directly.

A tool-call span in my data had this shape:

```json
{
  "mcp.method.name": "tools/call",
  "gen_ai.operation.name": "execute_tool",
  "gen_ai.tool.name": "list_email_threat_submissions",
  "jsonrpc.request.id": "7e91fbd2…",
  "mcp.protocol.version": "2025-06-18T00:00:00.0000000Z",
  "mcp.session.id": "uiaqj7gL…",
  "azure.ai_gateway.mcp.backend.id": "ts_func-mcp-phish_317c1fc4…"
}
```

Only `tools/call` carried `mcp.method.name` in my captures. `initialize`, `tools/list` and notifications appeared as ordinary HTTP requests on the tool-server route. For detections, key off the MCP method and tool attributes where they exist, and account for setup traffic separately.

Model call cost is a different signal from token usage. The gateway log has the estimated cost per request; the Foundry spans carry tokens when available. In a run with three calls, the log entries can look like this:

| Time | Model | Status | Estimated cost | Trace ID |
| --- | --- | --- | ---: | --- |
| 18:58:06 | `fdyphish43d8ba/gpt-5-6-luna` | 200 | 0.00180994 USD | `bc7932ca…` |
| 18:58:10 | `fdyphish43d8ba/gpt-5-6-luna` | 200 | 0.00152492 USD | `bc7932ca…` |
| 18:58:22 | `fdyphish43d8ba/gpt-5-6-luna` | 200 | 0.00324880 USD | `bc7932ca…` |

The project managed identity appears as the caller on those gateway logs. The corresponding Foundry dependency rows provide agent name, version and token usage; adding the gateway cost by trace ID gives a per-run view. Treat token sums as “when available,” not as billing data, because not every agent span in my capture carried `gen_ai.usage.*`.

One run in the data had tokens on the Foundry side but zero gateway model calls. That was version 7, which still called the deployment directly. In the later versions, gateway model-call counts and estimated cost appeared on the same trace. The join is therefore both a cost view and a useful check for model calls that bypass the gateway.

The gateway's **Payload logging** option adds tool arguments and results to its OTLP spans and logs. In my test, none of roughly 290 tool-call records had payload attributes before I enabled it; after enabling, the `tools/call` span and log gained `gen_ai.tool.call.arguments` and `gen_ai.tool.call.result`. It did not add client IP. Foundry tracing also records tool arguments and results independently.

> In this phishing workflow those records can contain email headers and bodies, URLs and investigation results. Foundry's `AppGenAIContent` table can hold prompts, model responses and full tool results, but by default those values may also be copied into `AppDependencies`. Registering `protectGenAISensitiveData` moves content out of dependency properties for newly ingested data, so `AppGenAIContent` can be protected separately; it does not change existing records. See [Microsoft's sensitive content guidance](https://learn.microsoft.com/azure/azure-monitor/app/protect-sensitive-content).
{: .prompt-tip}

In my sample, `AppGenAIContent` had 45 tool-result records, 15 `invoke_agent` records with prompts and responses, and 14 `chat` records with prompts and responses. Three invoke-agent records hit the configured size limit. These counts give an inventory without reading the data itself, but they do not prove that the content is stored only once or protected. In my workspace, some prompts, arguments and results were also present in `AppDependencies` properties.

The feature flag applies to new telemetry only. A table protection setting by itself is not enough if content continues to be copied into another table. I registered the preview feature before configuring the table protection:

```bash
az feature register --namespace Microsoft.Insights --name protectGenAISensitiveData
```

That extra content table also has an ingestion path of its own: a diagnostic setting on Application Insights does not forward `AppGenAIContent`. Keep that in mind when planning both access protection and the workspace where your responders will query it.

## 🔎 What the supporting hunts show

The query set in [ai-gateway-agent-hunting.md](https://github.com/pisinger/scripts-lib/blob/main/agentic/ai-gateway-agent-hunting.md) includes the KQL for these views. They help put the full trace in context without repeating every query in the post.

A small baseline shows which tools were used, how many agent runs called them and their normal latency in this sample:

| Tool | Calls | Runs | P50 | P95 |
| --- | ---: | ---: | ---: | ---: |
| `run_hunting_query` | 9 | 2 | 353 ms | 833 ms |
| `investigate_email` | 3 | 3 | 2,984 ms | 3,012 ms |
| `list_email_threat_submissions` | 3 | 3 | 2,803 ms | 4,344 ms |
| `get_incident` | 3 | 3 | 418 ms | 491 ms |
| `get_analyzed_email` | 2 | 2 | 1,175 ms | 2,014 ms |
| `lookup_threat_intel` | 2 | 2 | 773 ms | 1,076 ms |

The gateway tool span and function request share a trace ID and tool name. In my matched calls, 116 of 117 could be paired; the gateway added single to low double-digit milliseconds in this setup. That join gives an investigator a direct path from a tool call to the backend execution.

The denied request view also ties a failure to an identity when one is present:

| Result | Caller | Request | Failures |
| --- | --- | --- | ---: |
| 401 | `<no token>` | MCP tool server | 6 |
| 403 | `04b07795-8ddb-461a-bbee-02f9e1bf7b46` | MCP tool server | 2 |
| 403 | `14b66384-6808-4a88-9c85-9c86dfd129c6` | Model route | 1 |

The tool-server failures came from Entra-token tests; the model-route failure was the Foundry project managed identity before it had `AI Gateway Models User`. The gateway error type and phase identify why the request stopped, while the server span provides the status and caller claims.

Model spans add the selected backend and routing attempt. Gateway logs add estimated cost and caller identity; Foundry agent spans add token counts when available. A representative per-run join showed 9,352 input tokens, 9,197 cached tokens, 175 output tokens and $0.0004 estimated gateway cost for version 10. Version 7 had tokens but zero gateway model calls, exposing the direct deployment path.

## 🕳️ The missing client IP

> Every gateway `ClientIP` value in my data was `0.0.0.0`, even after I disabled Application Insights IP masking. 
{: .prompt-info}

The gateway's OTLP records did not include `client.address` or `X-Forwarded-For`. The function saw `192.168.0.1` for gateway calls, not the original caller. I sent a made-up `X-Forwarded-For` value through the gateway and directly to the function:

| Path | Header sent | Function `ClientIP` |
| --- | --- | --- |
| Direct to function | `198.51.100.9` | `198.51.100.9` |
| Through gateway | `203.0.113.7` | `192.168.0.1` |

The gateway neither forwarded my supplied header nor added its own. A direct function call can log the supplied header, which also means `ClientIP` is not trustworthy as an identity signal by itself.

The gateway observability reference lists `client.address` as an attribute, but none of my roughly 1,900 spans or 140 log records had it. The logging settings I found covered payload logging and token claim attributes, not IP logging or masking. Token claim copying did not help: Entra tokens for the `https://ai.gateway.azure.com` audience are v2 tokens and have no `ipaddr` claim. There are also no gateway diagnostic settings to produce an API Management gateway log with `CallerIpAddress`. The gateway can use IP internally for filtering and rate limits, but that address was not present in the telemetry I could query.

For a Foundry prompt agent, even a logged source IP may identify Microsoft-managed egress rather than a host you control. If network attribution matters, collect it at a point in your network path, such as a firewall on an injected subnet or a WAF in front of an endpoint that external clients can reach. For this setup, Entra caller claims (`azp`, `oid`, `tid`) are more useful for attribution than the gateway's IP field.

The other possible network locations each answer a different question:

| Observation point | What it can tell you | Limitation |
| --- | --- | --- |
| Firewall on an injected Foundry subnet | Egress destination, verdict and source address from your delegated subnet | Requires the networking path to use that subnet; existing Foundry resources may need redeployment for injection |
| Front Door or Application Gateway WAF | Client address and WAF verdict for traffic reaching that public edge | Useful only if callers cannot reach the gateway around the WAF |
| API Management v2 | `CallerIpAddress` and policy access to `context.Request.IpAddress` | This is APIM gateway capability, not a feature of the dedicated AI Gateway tier |

> The address is also personal data. Disabling IP masking is resource-wide for Application Insights, and it did not improve the gateway records in my test. I kept it enabled for the separate bypass signal in Function requests, but that signal is only a clue: a direct request whose `ClientIP` differs from the gateway's internal address may have bypassed the gateway, while a caller can also supply a misleading `X-Forwarded-For` header.
{: .prompt-info}

### Where a useful source address could come from

For a prompt agent, the caller is Microsoft-managed agent/tool-service compute, so even a logged address may be platform egress rather than a host you control. A network observation point answers a different question:

| Observation point | Signal | Main constraint |
| --- | --- | --- |
| Firewall on an injected Foundry subnet | Egress destination, source and verdict | Requires the agent's network path to use your delegated subnet |
| Front Door or Application Gateway WAF | Client address and WAF decision | The gateway must not be reachable around the WAF |
| API Management v2 | `CallerIpAddress` and `context.Request.IpAddress` | This is APIM gateway capability, not the dedicated AI Gateway tier |

For this setup, identity is more useful than IP. Entra-authenticated requests carry `azp`, `oid` and `tid`. With key authentication, the consumer key name appeared only on policy spans in my data, not on the `tools/call` spans, so caller attribution depends on whether a policy is active on that route.

## 📝 Takeaway

AI Gateway gives me MCP-aware spans, a trace ID spanning the agent and backend, caller identity in gateway logs and estimated model cost per call. The main operational catches are that its OTLP tables do not flow through Application Insights diagnostic settings, its logs do not show the caller IP in my tests, and tracing can retain sensitive prompts and tool results. 

> The [ai-gateway-agent-hunting.md reference](https://github.com/pisinger/scripts-lib/blob/main/agentic/ai-gateway-agent-hunting.md) has the supporting KQL queries; the full run query stays in this post.
{: .prompt-tip}
