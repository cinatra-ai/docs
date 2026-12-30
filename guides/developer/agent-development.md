# Agent Development Guide

Rules extracted from the email outreach agent audit. These apply to every agent built or compiled in the Cinatra agent builder.

## Self-Containment

An agent should be **as self-contained as possible** — everything it needs to execute its logic should live in its own package. This is what enables agents to be composed, moved, and tested in isolation.

**What an agent extension CAN contain:**
- The flow file `cinatra/oas.json` — instructions, step sequences, decision logic
- Scripts (shell, Python, JS) referenced in a skill and run by the large language model (LLM) on the sandboxed execution plane
- Extra reference files (prompt templates, lookup tables, config defaults)
- Pure LLM reasoning and content generation — no MCP needed for these

An agent package carries no `SKILL.md`. A skill ships in its own `skill` package, which the agent declares as a dependency (see Rule 6).

**What an agent MUST delegate to the platform (via MCP):**
- Data persistence: contacts, campaigns, runs, results, drafts
- External integrations: Gmail, LinkedIn, Apollo, WordPress, any connector
- Authentication and credentials: never stored in agent; platform handles all auth
- State across sessions: platform maintains run records, not the agent
- Other agents: invoked via agent-as-tool, never via direct imports

**The border is the MCP interface.** An agent crosses the border once — via MCP primitives. The platform never reaches into the agent. This symmetry is what makes composite agents possible: a well-bounded agent can be invoked by any orchestrator without coupling.

If you are tempted to replicate Cinatra data retrieval logic (pagination, DB schema, field mapping) inside an agent, that is a signal the MCP layer is missing a primitive — flag it and add the primitive instead of duplicating the logic.

---

## Structural Rules

**Rule 1 — packageName + packageVersion are required for reusable agents.**
Every agent that can be invoked by an orchestrator or installed from the registry must be published via `agent_registry_publish`. Publishing sets `packageName` (e.g. `@cinatra-agents/email-recipients`). Without `packageName`, the orchestrator cannot resolve the agent as a child tool.

**Rule 2 — `executionProvider: "wayflow"`.**
WayFlow (Cinatra's OAS Flow agent runtime) is the sole runtime. Set `executionProvider: "wayflow"` on every agent template (DB save) — the legacy values `"default"` and `"langgraph"` are migration artefacts and are no longer accepted by the validator. For Open Agent Specification (OAS) source packages on disk, the field is implicit (the OAS compiler emits it on derive); only DB-saved templates need to set it explicitly.

**Rule 3 — inputSchema must be a JSON Schema object, not a serialized string.**
The value of `inputSchema` must be a plain JSON object: `{ "type": "object", "properties": {...} }`. Do not pass a JSON-encoded string. The agent builder will reject string values at validation time.

**Rule 3a — `inputSchema.required` is the Agent-User Interaction Protocol (AG-UI) INTERRUPT specification.**
The runtime collects pre-run user input by emitting one AG-UI `INTERRUPT` event per field listed in `inputSchema.required` that is missing from the incoming `run.inputParams`. `inputSchema` IS the interrupt spec: no separate wizard definition, no `x-setup-steps` array. See "Collecting User Inputs" below for the full contract.

**Rule 4 — human-in-the-loop (HITL) gates belong in `approvalPolicy.steps`, not only in taskSpec prose.**
Declaring a human-in-the-loop gate only in the taskSpec text is not enforceable at runtime. All gates that pause execution for user approval must be registered in `approvalPolicy.steps` with a `riskClass` value. The taskSpec may describe the gate, but the `approvalPolicy` entry is authoritative.

**Rule 5 — A step that asks a person is declared, and core draws it.**
Declare what the step asks on its `InputMessageNode`: a review, a choice or a form. Core draws it with its own components, a choice and a decision form through agent-to-UI (A2UI). Do not write a custom renderer for a step and do not list one in `hitlScreens`. The extension checks report a step screen component that an extension declares in `cinatra.fieldRenderers` (`scripts/extensions/lib/conformance-rules.mjs`). See "Steps That Ask a Person" below.

---

## Collecting User Inputs — AG-UI INTERRUPT Pattern

Cinatra collects the missing required inputs of an agent before its flow starts.
It uses the AG-UI `INTERRUPT` event, the same event that a paused step uses, and
draws each input with core's generic schema form.

### Rule I.1: Define `inputSchema.required` for fields the user must supply

The agent template's `inputSchema` is a JSON Schema with `properties` and
`required`. Every property listed in `required` that is NOT present in the
incoming `run.inputParams` at execution time causes the runtime to emit one
AG-UI `INTERRUPT` event per missing field. The user (or another agent) fills the
field; the run resumes and either emits the next INTERRUPT or proceeds to the
agent's main task.

```json
{
  "type": "object",
  "properties": {
    "company_website": {
      "type": "string",
      "format": "uri",
      "description": "Target company URL to research"
    },
    "outreach_goal": {
      "type": "string",
      "enum": ["meeting", "demo", "partnership"],
      "description": "What we want from this outreach"
    }
  },
  "required": ["company_website", "outreach_goal"]
}
```

At execution start, the runtime emits INTERRUPT for `company_website` first,
then (after approval) for `outreach_goal`, then dispatches to the agent worker.

### Rule I.2: Declare the input, not its screen

The generic schema form draws an input from its schema. String, number, boolean,
enum, URL and email fields need no code. Give the input a `title` and a
`description`, and `"format": "multiline"` for a long text.

Do not write a renderer for an input and do not set `x-renderer` on it, also not
to group the inputs in one form.

### Rule I.3: Use `x-hidden: true` for fields the user never sees

Fields set by the runtime or by another agent (e.g. a parent orchestrator
writing a sub-field into a child agent's inputParams) should be marked
`"x-hidden": true`. The setup loop skips these — no INTERRUPT is emitted even
if the field is listed in `required`. If the field is missing at execution time
and no upstream writer populated it, the agent worker's input validation (via
`jsonSchemaToZod`) will reject the run.

### Retired patterns — do NOT use

These legacy patterns are no longer supported. They appear here so authors
migrating older templates can recognise unsupported vocabulary:

- **`x-setup-steps` compiler directive** — the compiler no longer emits this
  key. Existing templates that still carry `x-setup-steps` in their stored
  inputSchema have it harmlessly ignored by the dispatcher (which
  reads only `inputSchema.required` and `inputSchema.properties`).
- **Multi-step setup wizard (`setup-workspace.tsx`)** — no longer supported.
  `/agents/[slug]/new` now creates a `pending_input` run via
  `createPendingRunForZeroInputTemplate` and redirects to
  `/agents/[slug]/[runId]` immediately; field collection happens via
  INTERRUPTs after the worker dispatches.
- **Retired `agent_configure_instance` action** — no longer supported.
  The chat surface now uses `HitlApprovalPanel`, same as the workspace.
- **`saveSetupStep` / `saveSetupStepServerAction`** — deleted alongside the
  wizard. Values now flow through `approveReviewTaskServerAction(taskId, values)`.
- **`setupNonce` idempotency** — the wizard's per-step save loop is gone; the
  single-transaction merge in `approveReviewTaskInternal` makes a nonce
  unnecessary.
- **`__setup_nonce` / `__step_{id}_done` / `__agent_run_name` sentinel keys in
  inputParams** — the first two are no longer written. Run name lives on
  `agent_runs.title`. Legacy rows that still carry these
  keys are harmless (they do not match any schema property).

### Implementation reference

The runtime emission is in `packages/agents/src/execution.ts` (the
setup interrupt loop, inserted after `assertOrchestratorReady(template)` and
before the run is dispatched).
The value persistence is in
`packages/agents/src/review-task-actions.ts`
(`approveReviewTaskInternal` — merges `values` into
`agent_runs.inputParams[fieldName]` when
`planned_action.provenance.kind === "setup_field"`). The setup-branch resume
dispatcher sits in `packages/agents/src/resume-run-from-setup-approval.ts`; it compare-and-swaps
the run status from `pending_approval` back to `queued` and re-enters
`runAgentBuilderExecutionJob` so the setup loop runs again against the updated
`run.inputParams`.

---

## Behavioral Rules

**Rule 6 — Where an agent's instructions and skill live.**
The instructions can be the `system_prompt` of the flow's `Agent` component, or the `data.system` of a language-model step, in `cinatra/oas.json`. The `taskSpec` stored for the agent is the `system_prompt` of the first `Agent` that an `AgentNode` uses and that has one (`packages/agents/src/build-agent-template-seed.ts`); the validator rejects a `taskSpec` authored under `metadata.cinatra`. For each language-model step the bridge also reads a `SKILL.md`: the skill of a skill extension that the agent declares as a dependency. It still looks first for a co-located `skills/<slug>/SKILL.md`, but a new package cannot have one: the skill packaging check, which also runs at install, refuses a `SKILL.md` inside a non-skill extension (`scripts/audit/__tests__/skill-packaging-gate.test.mjs`), and `agent_source_write_files` refuses its text (`packages/agents/src/__tests__/agent-source-write-files-credential-scan.test.ts`). See [How a step uses a skill and a tool](../../references/platform/agent-spec.md#how-a-step-uses-a-skill-and-a-tool).

See `references/platform/agent-packaging.md` for the full agent extension layout and file templates.

**Rule 7 — The instructions include a `## What I retrieve myself (MCP)` section.**
This section lists every MCP tool the agent calls on its own initiative — data the agent fetches from the platform rather than receiving as user input. It is part of the self-retrieval boundary documentation (see the Input Boundary section in the compiler SKILL.md). It goes in the agent's instructions (`data.system` or `system_prompt`).

**Rule 8 — A SKILL.md may include scripts or auxiliary files.**
If a skill invokes shell scripts, Python files, or reference documents, those files live in the same skill directory alongside its SKILL.md. The catalog records their on-disk `sourcePath`; the model reads them through the catalog-restricted skill reader at the virtual path `/skills/<slug>`, and running them happens in the sandbox, never on the app host — see [Sandboxed execution and shell skills](../../references/platform/shell-skills.md).

**Rule 9 — Agents never access data via direct DB queries.**
All data reads and writes go through MCP primitives. An agent must never import or call Drizzle ORM, `pg`, or any database library directly. The platform owns the data layer; agents own the task logic.

---

## Composition Rules (Orchestrators)

**Rule 10 — An orchestrator's taskSpec delegates to child agents only for reusable business logic.**
The orchestrator does not re-implement reusable stage logic inline. Its taskSpec invokes child agent tools in sequence and passes outputs forward — it does not call MCP primitives for business logic that belongs in a leaf agent. *Exception:* init-only operations that are not independently reusable outside the workflow (per CONV-03) may be inlined as an explicit Stage 0 in the orchestrator's SKILL.md. The `## What I retrieve myself (MCP)` section must document all primitives called in these inline stages.

**Rule 11 — All child agents are declared in `agentDependencies`.**
`agentDependencies` is an object mapping child `packageName` values to semver ranges:
```json
{
  "@cinatra-agents/email-recipients": "^1.2.0",
  "@cinatra-agents/email-drafts": "^1.2.0"
}
```
The runtime resolves and installs these agents before the orchestrator runs.

**Rule 12 — Child agents must have `packageName` set.**
A child agent without `packageName` cannot be resolved by the orchestrator runtime. Publish the child agent via `agent_registry_publish` before wiring it into an orchestrator.

**Rule 13 — Pass inter-stage data via child agent tool outputs, not user inputs.**
If Stage 1 creates a `campaignId` that Stage 2 needs, the orchestrator receives that value as an output from the Stage 1 tool call and passes it as input to the Stage 2 tool call. The user is never asked for `campaignId` — they don't know it and don't need to.

**Rule 14 — If an MCP primitive is missing, add it — do not inline the logic.**
When the agent needs a platform operation that has no MCP tool, the right fix is to add the primitive to the relevant package's `handlers.ts` + `schemas.ts`. Inlining DB access or HTTP calls inside the agent is the wrong fix: it violates Rule 9, makes the agent non-portable, and duplicates logic the platform already owns.

**Rule 15 — The trigger target run-id has TWO intentional modes.**
A trigger persists "re-fire THIS run later" against a run id. There are two
modes and the divergence is **deliberate, not a bug** — do not "unify" it:

| Context | Trigger persists against | Why |
|---|---|---|
| **Standalone** `@cinatra-ai/trigger-agent` | its own run — `cinatra_run_id` → `agent_run_id` (`trigger-agent/cinatra/oas.json`, the `start_to_persist_cinatra_run_id` DataFlowEdge) | the standalone agent IS the thing being scheduled; re-firing it re-runs itself |
| **Embedded** `trigger-subflow` inside an orchestrator (e.g. email-outreach, or any scheduled-watcher orchestrator) | the **parent/orchestrator** run — *the semantic target is the parent run; the binding FIELD varies*: some orchestrators bind a dedicated `parentRunId`; email-outreach maps the root `cinatra_run_id` into the embedded `agent_run_id`. Do not assume a single field name. | a scheduled watcher must re-fire the *whole orchestrator*, not just its trigger subflow |

When authoring or reviewing an orchestrator that embeds a `trigger-subflow`,
the embedded copy's persist binding MUST target the PARENT/orchestrator
run (the binding field varies — a dedicated `parentRunId` field in some
orchestrators, a `cinatra_run_id` → `agent_run_id` mapping in email-outreach), and the
standalone trigger-agent MUST key by its own `cinatra_run_id`. A reviewer/auditor agent must NOT flag this divergence as
an inconsistency — it is the contract. (The two copies are intentionally
maintained separately; there is no shared subflow source because the run-id
binding is the one thing that legitimately differs.)

---

## Steps That Ask a Person

Use a step that asks a person when the flow needs an answer before it goes on: a review of an artifact, a pick from a list, or a few fields to fill. The step is an `InputMessageNode` in the root flow of `cinatra/oas.json`. The run pauses there, core draws the step, and the person's answer is the output of the node.

### When to use

- Stage N+1 must run only after a person has reviewed the output of stage N.
- The flow needs a pick or a value that no earlier step can supply.

### Declare what the step asks

Set `requiresApproval: true` and one declaration under the node's `metadata.cinatra`:

| The step asks for | Declaration | What core draws |
|---|---|---|
| A review of artifacts | `artifactReview.targetsInput`, the name of the run input that holds the artifacts | Core's review card |
| A choice from a list | `choice`, with `surfaceGateInputs: true` | An A2UI choice surface |
| A form | `inputMessageSchema`, a JSON Schema object with one property per field | An A2UI form surface when the form asks a decision, otherwise the generic schema form |

A choice step looks like this:

```json
{
  "component_type": "InputMessageNode",
  "id": "pick-topic",
  "name": "pick-topic",
  "inputs": [{ "title": "candidates", "type": "array", "items": { "type": "object" } }],
  "outputs": [{ "title": "picked", "type": "string" }],
  "branches": ["next"],
  "metadata": {
    "cinatra": {
      "requiresApproval": true,
      "surfaceGateInputs": true,
      "choice": {
        "rowsFrom": "candidates",
        "selection": "one",
        "minSelected": 1,
        "question": "Which topic?",
        "submitLabel": "Use it",
        "emptyText": "There is no topic to choose from.",
        "errorText": "The topics cannot be read."
      }
    }
  }
}
```

The node names no renderer. Core builds the surface from the declaration with the components of its catalogue: `Column`, `Text`, `ChoicePicker`, `Button`, `CheckBox`, `TextField` and `DateTimeInput`.

### Two limits of a form

- A yes/no field is part of a form surface only when the step gives it a value. Without one, the generic schema form draws the whole step.
- A form that asks no decision is drawn by the generic schema form. A decision is a required string field with `"x-required": true` and its answers as `oneOf`, each exactly `{ "const", "title" }`.

See [A2UI usage in Cinatra](../../references/platform/a2ui-usage.md) for every key of the three declarations, the fields of a form and the catalogue.

---

## Reference Implementation

The email outreach campaign agent (`agents/email-outreach/`) is the canonical reference implementation for these rules. It demonstrates:
- An orchestrator delegating to 4 published leaf agents via `agentDependencies`
- Instructions with `## What I retrieve myself (MCP)` sections
- HITL gates declared in `approvalPolicy.steps` (recipient approval, send confirmation)
- `executionProvider: "wayflow"` on all agents
- Stage agents with `packageName` set and published to Verdaccio (an npm-compatible registry)
