# Agent Spec — Compact OAS Flow (`oas.json`)

> See also: packages/agents/AGENTS.md — implementation details

> **Canonical filename:** The canonical on-disk path is
> `agents/<vendor>/<slug>/cinatra/oas.json`. The loader/handlers also
> recognise `agents/<slug>/cinatra/agent.json` and
> `agents/<slug>/agent.json` as transitional fallbacks, but all new agents
> MUST be written as `oas.json` in the vendor-namespaced path. Both the live
> Model Context Protocol (MCP) schemas and the runtime resolver (`resolveAgentJsonPath`) treat
> `oas.json` as the only canonical name. References to `agent.json` below
> are about example content, not the canonical on-disk filename.

The file content uses the compact Open Agent Specification (OAS) Flow 26.1.0 format. Root-level fields are now `agentspec_version: "26.1.0"` and `component_type: "Flow"`; all Cinatra-specific metadata lives under `metadata.cinatra`. This document is the canonical reference. The filename `agent-spec.md` is retained for link stability — the current format is NOT v2; it is OAS Flow. See the `## What Changed` table below for the full legacy → current mapping.

Related docs:
- `references/platform/agent-packaging.md` — layout conventions, templates, install paths
- `references/platform/ensure-agent-package.md` — startup scan + ZIP install mechanics
- `packages/agents/src/oas-compiler.ts` — live compiler (source of truth for derivation)
- `packages/agents/src/validate-agent-json.ts` — live validator (source of truth for rejection rules)
- `packages/agents/AGENTS.md` §OAS compiler — package-scoped reference

---

## What Changed (v2 → OAS Flow)

| v2 (nested) | OAS Flow (compact) |
|---|---|
| `componentType: "Agent"` at root | `component_type: "Flow"` at root |
| `metadata.cinatra.formatVersion: 2` | `agentspec_version: "26.1.0"` at root |
| `metadata.cinatra.inputSchema` (authored) | derived by compiler from `StartNode.inputs` |
| `metadata.cinatra.outputSchema` (authored) | derived by compiler from `EndNode.outputs` |
| `metadata.cinatra.prompt` (authored) | sourced from `Agent.system_prompt` component |
| `metadata.cinatra.taskSpec` (authored) | rejected — moved to `Agent.system_prompt` |
| `metadata.cinatra.approvalPolicy` (authored) | derived by compiler from the step nodes (see [Step kinds](#step-kinds)) |
| `metadata.cinatra.compiledPlan` (authored) | rejected — always `[]`, produced at compile time |
| `validateAgentJsonV2()` | `validateOasAgentJson()` |
| `AgentJsonV2` type | DELETED |

---

## Full OAS Flow Shape

<!-- Golden leaf reference — modeled on the standalone email-recipient-selection-agent package (authored as cinatra/oas.json in its repo) -->
```json
{
  "agentspec_version": "26.1.0",
  "component_type": "Flow",
  "id": "email-recipients-flow",
  "name": "Recipient Generator",
  "metadata": {
    "cinatra": {
      "type": "leaf",
      "hitlScreens": [
        "@cinatra-ai/email-outreach-agent:list-picker",
        "@cinatra-ai/reviewer-agent:output"
      ]
    }
  },
  "inputs": [
    { "title": "campaignId", "type": "string", "format": "uuid", "default": "" },
    { "title": "accountScope", "type": "object" }
  ],
  "outputs": [
    { "title": "campaignId", "type": "string", "format": "uuid" },
    { "title": "recipientCount", "type": "integer" },
    { "title": "confirmedRecipients", "type": "array", "items": { "type": "object" } }
  ],
  "start_node": { "$component_ref": "start" },
  "nodes": [
    { "$component_ref": "start" },
    { "$component_ref": "generate" },
    { "$component_ref": "end" }
  ],
  "control_flow_connections": [
    {
      "component_type": "ControlFlowEdge",
      "name": "start_to_generate",
      "from_node": { "$component_ref": "start" },
      "to_node": { "$component_ref": "generate" }
    },
    {
      "component_type": "ControlFlowEdge",
      "name": "generate_to_end",
      "from_node": { "$component_ref": "generate" },
      "to_node": { "$component_ref": "end" }
    }
  ],
  "data_flow_connections": [
    {
      "component_type": "DataFlowEdge",
      "name": "start_to_generate_campaignId",
      "source_node": { "$component_ref": "start" },
      "source_output": "campaignId",
      "destination_node": { "$component_ref": "generate" },
      "destination_input": "campaignId"
    },
    {
      "component_type": "DataFlowEdge",
      "name": "start_to_generate_accountScope",
      "source_node": { "$component_ref": "start" },
      "source_output": "accountScope",
      "destination_node": { "$component_ref": "generate" },
      "destination_input": "accountScope"
    },
    {
      "component_type": "DataFlowEdge",
      "name": "start_to_end_campaignId",
      "source_node": { "$component_ref": "start" },
      "source_output": "campaignId",
      "destination_node": { "$component_ref": "end" },
      "destination_input": "campaignId"
    },
    {
      "component_type": "DataFlowEdge",
      "name": "generate_to_end_recipientCount",
      "source_node": { "$component_ref": "generate" },
      "source_output": "recipientCount",
      "destination_node": { "$component_ref": "end" },
      "destination_input": "recipientCount"
    },
    {
      "component_type": "DataFlowEdge",
      "name": "generate_to_end_confirmedRecipients",
      "source_node": { "$component_ref": "generate" },
      "source_output": "confirmedRecipients",
      "destination_node": { "$component_ref": "end" },
      "destination_input": "confirmedRecipients"
    }
  ],
  "$referenced_components": {
    "start": {
      "component_type": "StartNode",
      "id": "start",
      "name": "Inputs",
      "metadata": {
        "cinatra": {
          "required": ["accountScope"],
          "hidden": ["campaignId"],
          "inputRenderers": {
            "accountScope": "@cinatra-ai/email-outreach-agent:list-picker"
          }
        }
      },
      "inputs": [
        { "title": "campaignId", "type": "string", "format": "uuid", "default": "" },
        { "title": "accountScope", "type": "object" }
      ]
    },
    "generate": {
      "component_type": "AgentNode",
      "id": "generate",
      "name": "Generate recipient list",
      "metadata": {
        "cinatra": {
          "riskClass": "read_only",
          "requiresApproval": true,
          "renderer": "@cinatra-ai/email-recipient-selection-agent:output",
          "a2uiSurfaceId": "email-recipients:step-1:output"
        }
      },
      "inputs": [
        { "title": "campaignId", "type": "string", "format": "uuid" },
        { "title": "accountScope", "type": "object" }
      ],
      "outputs": [
        { "title": "recipientCount", "type": "integer" },
        { "title": "confirmedRecipients", "type": "array", "items": { "type": "object" } }
      ],
      "agent": { "$component_ref": "agent-recipients" }
    },
    "end": {
      "component_type": "EndNode",
      "id": "end",
      "name": "End",
      "outputs": [
        { "title": "campaignId", "type": "string", "format": "uuid" },
        { "title": "recipientCount", "type": "integer" },
        { "title": "confirmedRecipients", "type": "array", "items": { "type": "object" } }
      ]
    },
    "agent-recipients": {
      "component_type": "Agent",
      "id": "agent-recipients",
      "name": "Recipient generator agent",
      "llm_config": {
        "component_type": "OpenAiConfig",
        "id": "recipients-llm-config",
        "model_id": "gpt-4o"
      },
      "system_prompt": "You are a campaign recipient selection agent...",
      "metadata": {
        "cinatra": {
          "packageName": "@cinatra-ai/email-recipient-selection-agent"
        }
      }
    }
  }
}
```

Every `$component_ref` in this example points at a component that the same
`$referenced_components` map defines, and the language-model config is defined
inline on the `Agent`. A flow may not point at a component it does not define
(see [Component references](#component-references)). The example passes
`validateOasAgentJson`.

---

## Field Reference

### Top-level fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `agentspec_version` | `"26.1.0"` (literal) | Yes | Anything else is rejected by `validateOasFlowStructural`. |
| `component_type` | `"Flow"` (literal) | Yes | Identifies the compact OAS envelope. |
| `id` | `string` | Yes | Stable human-readable id (convention: `<slug>-flow`). |
| `name` | `string` | Yes | Display name. |
| `metadata.cinatra.type` | `"leaf" \| "orchestrator" \| "node" \| "flow"` | Yes | Determines compile topology. The compiler accepts both the legacy values (`leaf` / `orchestrator`) and the OAS-aligned ones (`node` / `flow`). |
| `metadata.cinatra.hitlScreens` | `string[]` | No | Namespaced `@<vendor>/<package-slug>:<renderer-id>` ids of human-in-the-loop (HITL) renderers this agent may emit (e.g. `@cinatra-ai/email-outreach-agent:list-picker`). |
| `inputs` | `PropertySchema[]` | Yes | Flat JSON Schema property list — compiler derives `inputSchema` from this + StartNode. |
| `outputs` | `PropertySchema[]` | Yes | Flat JSON Schema property list — compiler derives `outputSchema` from EndNode. |
| `start_node` | `{ $component_ref: string }` | Yes | Must resolve to a StartNode inside `$referenced_components`. |
| `nodes` | `{ $component_ref: string }[]` | Yes | All flow nodes (the StartNode, every step node, any other node, and the EndNode). Array order is NOT execution order — see BFS topology. |
| `control_flow_connections` | `ControlFlowEdge[]` | Yes | Compiler traverses these to derive step order. |
| `data_flow_connections` | `DataFlowEdge[]` | No | Compiler uses these to derive per-step `inputMapping`. |
| `$referenced_components` | `Record<string, unknown>` | Yes | Local component registry. Must contain exactly one StartNode and exactly one EndNode (validator cases 40, 41). |

### StartNode `metadata.cinatra` extensions

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `required` | `string[]` | No | Input ids that must be present in `agent_runs.inputParams` before the setup interrupt loop falls through to runtime (WayFlow) dispatch. |
| `hidden` | `string[]` | No | Input ids suppressed from the setup form UI. Compiler still threads them into `inputSchema`. |
| `inputRenderers` | `Record<string, string>` | No | Maps input id → namespaced `x-renderer` id (e.g. `@cinatra-ai/email-outreach-agent:cta`). |
| `inputTitles` | `Record<string, string>` | No | Human-readable label overrides per input id, shown in the setup UI. |

### AgentNode `metadata.cinatra` extensions

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `riskClass` | `string` | No | Surfaced as `step.riskClass` for UI risk badges (e.g. `"read_only"`, `"send_external_message"`). |
| `requiresApproval` | `boolean` | No | Drives HITL gate. Leaf defaults may apply via `mergeParentLeafCinatra`. |
| `renderer` | `string` | No | Namespaced `x-renderer` id; emitted as `step.xRenderer` in compiled output. |
| `a2uiSurfaceId` | `string` | No | agent-to-UI (A2UI) protocol catalog surface id. Emitted as `step.a2uiSurfaceId`. |
| `a2uiSurfaceIdOverride` | `string` | No | **Consumed by `mergeParentLeafCinatra`; never re-emitted in compiled output.** Only valid when `hitlOwnedBy === "childAgent"`. |
| `hitlOwnedBy` | `"childAgent" \| "self"` | No | Indicates which actor gates HITL. `"childAgent"` = defer to sub-agent's own approval policy; `"self"` = this step gates. |
| `description` | `string` | No | Prose shown in admin views. |

### Step kinds

Each node in `$referenced_components` has a `component_type`. The compiler makes
a step of three of them and lists the steps, in graph order, in the approval
policy (`packages/agents/src/oas-compiler.ts`):

| `component_type` | What it does |
|---|---|
| `AgentNode` | Runs an agent. Its `agent` reference names an `Agent`, or an `A2AAgent` that stands for a child agent. It carries `riskClass`, `requiresApproval` and the other fields in the table above. |
| `InputMessageNode` | A human-in-the-loop gate that collects input from a person. It declares exactly one output, and that output is a string. The validator reports a gate with no output, with more than one output, or with a non-string output. See the [WayFlow `InputMessageNode` contract](wayflow-input-message-node-contract.md), and [`input-required` is multi-turn](agent-packaging.md#input-required-is-multi-turn-not-first-turn) for when a gate pauses the run. |
| `FlowNode` | Runs the flow named by its `subflow` reference as one step. |

These kinds are not steps:

- `StartNode` and `EndNode` are the entry and the exit. A flow has exactly one
  of each. A `StartNode` with a required input that is not hidden also counts
  as step 0, the setup step.
- `ParallelFlowNode` runs the flows in its `subflows` list at the same time and
  joins their outputs. The list must hold at least one flow.
- `ApiNode` is a call node. The runtime calls it without the approval policy.
  An `ApiNode` that posts to `/api/llm-bridge` runs a language-model step,
  described next.

Shipped flows also use other Agent Spec node kinds, such as `BranchingNode` and
`OutputMessageNode`. The compiler makes no step of them.

### How a step uses a skill and a tool

A language-model step is an `ApiNode` whose `url` is
`{{CINATRA_BASE_URL}}/api/llm-bridge` and whose `data` holds the call:

- **`agent_id`** — the agent slug. It is required. The validator fails a bridge
  `ApiNode` that has no `agent_id` in `data`, `body` or `config`.
- **The instructions** — `data.system` and `data.user` hold the step's own
  instructions.
- **A skill** — the bridge also reads a `SKILL.md` for the step. It looks for
  the co-located file `skills/<slug>/SKILL.md` in the agent's own package.
  When that file is absent, it reads the skill of a skill extension that the
  agent declares as a dependency (a dependency with no role, on a skill
  extension that holds one skill bundle). `data.skill_source_path` names a
  `SKILL.md` path to read instead.
- **Which package** — the flow file does not name the agent's package. The
  platform attaches a run token to each bridge call. The bridge reads the
  full package name from the agent that the run executes, and it uses the name
  only when its slug equals `agent_id`. Then two vendors that ship the same
  slug each reach their own skill. Without a run, or when the slug differs,
  the bridge looks up the bare slug. A bare slug that two vendors ship, with
  neither of them `cinatra-ai`, yields no skill. A body field `agent_run_id` is
  optional; see [`agent_run_id` injection](../../guides/developer/developing-agents.md#agent_run_id-injection-follows-the-email-outreach-pattern).
- **The co-located file in practice** — the chat builder writes the co-located
  `skills/<slug>/SKILL.md` together with `package.json`. The skill packaging
  check reports a `SKILL.md` in a non-skill extension, and a list of legacy
  exceptions covers packages that already had one.
- **The tools** — `data.toolbox_ids` lists the toolboxes the step may use. The
  id `cinatra-mcp` is the platform MCP server, and other ids name registered
  external MCP servers. `web_search` is a built-in tool of the model provider.
  When `toolbox_ids` is absent, the step gets `["cinatra-mcp"]`. To offer the
  step only some tools of the platform MCP server, such as the tool of a
  connector, see [Tools of a model step](#tools-of-a-model-step).
- **A flow-wide list** — when the flow declares `metadata.cinatra.toolboxes`,
  every bridge `ApiNode` must carry `data.toolbox_ids` in the flow file. The
  validator reports a bridge `ApiNode` that does not.

These rules are tested in `packages/agents/src/__tests__/scan-oas-llm-bridge-wiring.test.ts`,
`packages/agents/src/__tests__/oas-compiler-toolboxes.test.ts`,
`src/app/api/llm-bridge/__tests__/toolboxes-routing.test.ts` and
`src/app/api/llm-bridge/__tests__/skill-auto-discovery-multivendor.test.ts`.

### Tools of a model step

A model step can let the model call a tool that a connector registers. The
author names the tool on the step, the platform offers it to the model, and the
tool's result goes back to the model.

- **Declare the tool.** A connector registers a tool with `ctx.mcp.registerTool`
  (see [the `register(ctx)` server entry](extension-kinds/authoring-connector-extensions.md#the-registerctx-server-entry)).
  The agent author writes the tool's name in `metadata.cinatra.tools` of the
  model step, which is the `ApiNode` that posts to `/api/llm-bridge`:

  ```json
  "metadata": { "cinatra": { "tools": ["summarize_page"] } }
  ```

  The value is a list of tool names. Each name is in lower case, is not empty,
  has no whitespace and appears once. The check of the flow file refuses a list
  of another form, the key on a node that is not a model step, and two model
  steps that share an `id` when one of them declares tools. The platform reads a
  step's declaration by the step's `id`.
- **What the model is offered.** The platform reads the declaration from the
  flow file that the run executes, and not from the request of the step. A step
  without the key keeps the offer of its `toolbox_ids`. A step with the key is
  offered only the tools its list names, and an empty list means no tool at all.
  - The platform MCP server is offered only when `toolbox_ids` holds
    `cinatra-mcp`, which it does when `toolbox_ids` is absent. It is offered
    with the declared names that it serves to this run.
  - `web_search` stays only when the list names `web_search`. The skill tool
    stays only when the list names `shell`.
  - An outside MCP server of `toolbox_ids` stays only when it lists a declared
    name, and then only with that name.
  - A model provider without native MCP support is not offered the platform MCP
    server.
- **The call.** The offer carries a token that belongs to the run. The model's
  call reaches the platform MCP server with that token, and is made as the
  person who started the run, in the run's organization and within the agent's
  scope. The server checks it as it checks any other call, and refuses a tool
  that the list does not name. No person approves each call: a model step is an
  `ApiNode`, which the runtime calls without the approval policy, and the
  platform MCP server is offered with automatic execution. A tool that sends a
  message or publishes is the exception. Its connector declares `outward` in the
  registration, and the platform serves a call of that tool only with the
  decision that a person recorded for the step, which the call uses up. The step
  is the one that declares `metadata.cinatra.publishes: true`, or sits inside a
  top-level step that does. A call without that decision is refused. To have a
  person decide before another model step runs, put an `InputMessageNode` gate
  before it.
- **The result.** The server answers the call with the connector's result as an
  MCP tool result. The result is JSON text, and it also comes in structured
  form: an object as it is, a list as `{ "items": [...] }`, and any other value
  as `{ "result": value }`. The provider gives the result to the model, and the
  model's final answer is the answer of the step. The bridge returns that answer
  to the flow as the step's response: `{ "output": "<text>" }`, or the JSON
  value itself when the answer is JSON.

The core test `made-up-extension-border-proof.test.ts`, points
`agent.model-step-calls-connector-tool` and
`agent.model-step-tool-answer-is-stored-with-the-run`, shows for an agent and a
connector that no product code names that the declared tool is offered to the
model, that the model's call reaches the connector's handler, and that the
model's answer is stored with the finished run. It does not run the bridge
route, the HTTP call to the platform MCP server or the flow runtime: the model
provider is scripted and the call goes over an in-memory transport. The route's
answer and the flow runtime's carry of that answer to a later step are run by
`declared-step-failure.test.ts` and `test_bridge_declared_failure_no_retry.py`.

### Object type annotations

Cinatra agents may declare the object types they produce as output. The declaration is placed **inline on the output port** that carries the object's id, as a `cinatra` custom keyword directly on the JSON Schema property. This follows OAS 26.1.0 §6.3 which defines output ports as JSON Schema `Property` objects and permits custom keyword annotations inline.

**Schema** (snake_case in JSON, all fields except `object_type` are optional):

```typescript
outputs[*].cinatra?: {
  object_type: string;         // @scope/package:local-id (validated at compile time)
  display_name?: string;       // Human-readable label (defaults to port title)
  category?: "profile" | "content" | "project" | "idea" | "report"; // defaults to "report"
  canonical_keys?: string[];   // Identity-resolution keys for dedup
  identity_key?: string;       // Data field used as Graphiti dedup key (e.g. "cinatra_agent_run_id")
};
```

**Compile-time validation:**
1. Each `object_type` is validated against the namespace regex `/^@[\w-]+\/[\w-]+:[\w-]+$/`. Failed entries return `{ ok: false, error: ... }`.
2. Type IDs already registered statically by `@cinatra/*` packages are accepted; the install hook skips creating a duplicate dynamic row. A category mismatch with the static registration emits `console.warn` but does not fail compile.
3. Type IDs not statically registered are inserted into `cinatra.dynamic_object_types` at install time with `source: "install"`, `status: "active"`.

**Example (orchestrator outputting a campaign id):**

```json
{
  "metadata": {
    "cinatra": { "type": "orchestrator" }
  },
  "outputs": [
    {
      "title": "campaignId",
      "type": "string",
      "format": "uuid",
      "cinatra": {
        "object_type": "@cinatra/campaigns:campaign",
        "display_name": "Email Outreach Campaign",
        "category": "project",
        "canonical_keys": ["name", "offeringCompanyWebsite", "cinatraAgentRunId"],
        "identity_key": "cinatra_agent_run_id"
      }
    }
  ]
}
```

Lifecycle: classifier proposes → admin approves → MCP register → agent install registers.

---

## Validator Rules

Implemented in `packages/agents/src/validate-agent-json.ts` (`validateOasAgentJson`):

1. `validateOasFlowStructural` — Zod parse of flowSchema (agentspec_version=26.1.0, component_type=Flow, required arrays).
2. Root-level legacy field rejection: `componentType` (leftover from v2).
3. `metadata.cinatra` legacy-field rejection: `formatVersion`, `executionMode`, `approvalPolicy`, `compiledPlan`, `inputSchema`, `outputSchema`, `prompt`, `taskSpec`.
4. Per-AgentNode semantic checks: `hitlOwnedBy ∈ {childAgent, self}`, `a2uiSurfaceIdOverride` only valid when `hitlOwnedBy === "childAgent"`, `requiresApproval` boolean.
5. Case 38 — every `$component_ref` resolves inside the `$referenced_components` of the flow that contains it. The validator keeps no list of shared ids (`KNOWN_GLOBAL_IDS` is empty in `packages/agents/src/validate-agent-json.ts`). A reference to a component the flow does not define fails with `unresolved $component_ref`. A nested flow that has its own `$referenced_components` resolves its references only against its own map, not against the flow around it.
6. Case 39 — no duplicate node ids in the `nodes` array.
7. Case 40 — exactly one `StartNode` in `$referenced_components`.
8. Case 41 — exactly one `EndNode` in `$referenced_components`.

---

## Component references

> **Define every component in the flow.** The validator accepts a
> `$component_ref` only when the `$referenced_components` of the flow that
> contains it defines that id (Validator Rule 5). The validator keeps no list
> of shared ids (`KNOWN_GLOBAL_IDS` is empty in
> `packages/agents/src/validate-agent-json.ts`), so a flow that points at a
> shared id, such as `shared-llm-config`, does not pass `agent_source_validate`.
> A package ships no shared components file. Define the language-model config
> in the flow that uses it, as the [full example](#full-oas-flow-shape) does.

The compiler resolves a component reference (`{ "$component_ref": "<id>" }`)
against the flow's local `$referenced_components` map. Its code also has a
second lookup in a global registry file under the dev extension root
(`_shared/cinatra/components.json`), and it continues with an empty registry
when that file is absent. Do not rely on that lookup: `validateOasAgentJson`
refuses any id that is not local. An unresolved id throws; cycles throw too
(the walker tracks `visited` per resolution pass).

| Lookup | Source | Behavior on miss |
|--------|--------|------------------|
| Local | `parsed.$referenced_components` | The compiler tries its global registry; the validator refuses the id |
| (cycle) | `visited: Set<string>` per walk | Throw `cycle detected at component id {id}` |

```typescript
// From packages/agents/src/oas-compiler.ts:684-698
function resolveComponentRef(
  id: string,
  localRefs: Record<string, unknown>,
  globalRegistry: Record<string, unknown>,
  visited: Set<string>,
): Record<string, unknown> {
  if (visited.has(id)) throw new Error(`cycle detected at component id ${id}`);
  visited.add(id);
  const local = localRefs[id];
  if (local && typeof local === "object") return local as Record<string, unknown>;
  const global = globalRegistry[id];
  if (global && typeof global === "object") return global as Record<string, unknown>;
  throw new Error(
    `unresolved component ref: ${id} (looked in local $referenced_components and global registry)`,
  );
}
```

**Do not add per-package `components.json` files.** Package-specific `Agent` / `A2AAgent` / `ServerTool` components live under each `agent.json`'s `$referenced_components` map. The validator accepts no shared id, so define the large language model (LLM) config and any agent-to-agent (A2A) connection config in the flow that uses them.

---

## BFS Topology

Step order follows breadth-first search (BFS) from `start_node` via `control_flow_connections`, NOT the `parsed.nodes` array index (peer-review fix #2). The compiler:

- Builds an adjacency map from `control_flow_connections` (`from_node.$component_ref` → `to_node.$component_ref`).
- Deduplicates identical `(from, to)` edges inline (`oas-compiler.ts:495`) so queue operations are not wasted and step ordering is not muddled.
- Seeds the BFS queue from `parsed.start_node.$component_ref`.
- Appends any disconnected nodes in array order as a safety net (`oas-compiler.ts:511`); the structural validator should reject the upstream condition before compile is reached.
- Assigns `stepNumber` 1-indexed across the BFS-ordered step nodes (`AgentNode`, `InputMessageNode` and `FlowNode`, see [Step kinds](#step-kinds)). `EndNode` is never a step. A `StartNode` with a required input that is not hidden becomes step 0.

The BFS topology guarantees that adding a new linear leaf or re-ordering the `nodes` array does not change emitted step order: only the control_flow graph shape determines step sequence.

---

## Compiled Output (CompiledAgentOas)

`compileOasAgentJson` returns a discriminated union (peer-review fix #1) — callers branch on `.ok` instead of the legacy null-or-throw mix:

```typescript
// From packages/agents/src/oas-compiler.ts:386-397
export type CompiledAgentOas = {
  approvalPolicy: { steps: CompiledAgentOasStep[] };
  inputSchema: Record<string, unknown>;
  outputSchema: Record<string, unknown> | null;
  prompt: string | null;
  packageName: string | null;
  packageVersion: string | null;
  agentDependencies: Record<string, string>;
  type: "leaf" | "orchestrator";
  compiledPlan: [];
  hitlScreens: string[];
};
```

```typescript
// From packages/agents/src/oas-compiler.ts:371-384
export type CompiledAgentOasStep = {
  stepNumber: number;
  riskClass?: string;
  requiresApproval: boolean;
  xRenderer?: string;
  description?: string;
  name?: string;
  a2uiSurfaceId?: string;
  hitlOwnedBy?: "childAgent" | "self";
  childAgent?: {
    packageName: string;
    inputMapping: Record<string, string>;
  };
};
```

The `CompileOasResult` union has two branches:

```typescript
// From packages/agents/src/oas-compiler.ts:400-402
export type CompileOasResult =
  | { ok: true; value: CompiledAgentOas }
  | { ok: false; error: string };
```

---

## Reference Files

| Role | Path |
|------|------|
| Orchestrator | `email-outreach-agent` repo → `cinatra/oas.json` |
| Leaf | `email-recipient-selection-agent` repo → `cinatra/oas.json` |
| Leaf | `email-drafting-agent` repo → `cinatra/oas.json` |
| Leaf | `reviewer-agent` repo → `cinatra/oas.json` |
| Leaf | `email-delivery-agent` repo → `cinatra/oas.json` |
| Compiler source | `packages/agents/src/oas-compiler.ts` |
| Validator source | `packages/agents/src/validate-agent-json.ts` |
