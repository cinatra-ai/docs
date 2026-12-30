# Agent Context Slots

Audience: developers retrofitting an existing agent Open Agent Specification (OAS) to consume
semantic-artifact context, or designing a new agent that needs typed
context inputs.

This guide covers the `contextSlots` contract: schema, resolver
semantics, the **explicit context-selection-agent invocation** pattern, human-in-the-loop (HITL)
renderer flow, and the `run_context_selections` audit trail.

## What "context" means here

An agent's **context** is the set of artifact references it consumes as grounding input. The durable artifact lives in the Objects layer (see [Artifacts](../../references/platform/artifacts.md)); a run pins specific artifact versions at selection time so the run is replay-safe even if the artifact is later edited. **Context is not an extension kind.** It is surfaced by two things working together: the built-in `@cinatra-ai/context-selection-agent` (a `kind:"agent"` extension), which resolves slots and writes the audit row; and the `contextSlots` declaration this guide describes, which a consuming agent's author adds to its OAS. The user-facing definition lives in [Concepts: Context](../../references/glossary.md#context).

The rest of this page is the developer contract for that `contextSlots` declaration.

> **Mechanism: explicit OAS sub-agent invocation, NOT runtime
> auto-wiring.** There is no runtime patch that splices
> context-selection-agent calls into a parent's flow. A context slot is wired
> by an **explicit `context-selection-agent` FlowNode the agent author adds to
> its own OAS** — see "Explicit context-selection-agent invocation" below.

## TL;DR

An agent that needs typed context declares `contextSlots:
AgentContextSlot[]` on its OAS `metadata.cinatra.contextSlots`, declares
`@cinatra-ai/context-selection-agent` in its package's `package.json`
`cinatra.agentDependencies`, and **explicitly includes one
`context-selection-agent` FlowNode per slot before the first slot-consuming
node**. That FlowNode resolves the slot to a set of
pinned artifact refs, opens the ContextSelector HITL renderer when
`selectionMode === "interactive"`, writes a `run_context_selections`
audit row per selected ref, and emits `output_data.contextRefs`, which a
data-flow edge feeds into the consuming node's `contextSlotBindings`
input. **Invocation is child-local** — each agent owns its own
context-selection-agent FlowNode + its own three-key audit pin. A parent
orchestrator does NOT fan-out a single context-selection-agent call to its
children, and does NOT declare `@cinatra-ai/context-selection-agent` unless the
parent itself declares `contextSlots`.

## Slot schema

```typescript
type AgentContextSlot = {
  slotId: string;
  acceptedArtifactExtensions: Array<            // the entries are alternatives
    | string                                    // an artifact package name
    | { artifact?: string; mimeTypes?: string[] } // at least one of the two
  >;
  selectionMode: "interactive" | "autonomous";
  resolutionMode: "override" | "accumulate";
  minItems?: number;                            // default 0
  maxItems?: number;                            // optional cap
  readableOnly?: boolean;                       // capability-registry gate
};
```

Lives on the agent OAS at `metadata.cinatra.contextSlots`. The package check,
the install and the flow loader refuse a list that breaks a rule for its fields below, and an
unknown key in a slot or in an entry.

### `slotId`

Unique in one `contextSlots` list; a list that declares an id twice is refused. An id has only
the letters a to z in either case and digits, starts with a letter, and can have single `-` or `_` between
letters or digits: `voice`, `brandVoice`, `brand-voice`. It names the
`context-selection-agent` FlowNode + the data-flow edge into the consuming node.

### `acceptedArtifactExtensions`

A list with at least one entry. The entries are alternatives: an item fits the
slot when it fits one of them.

| Entry | What the slot offers |
| --- | --- |
| `"@vendor/voice-artifact"` | every item of that package |
| `{ "artifact": "@vendor/voice-artifact" }` | the same |
| `{ "mimeTypes": ["application/pdf"] }` | the PDF files of every package |
| `{ "artifact": "@vendor/voice-artifact", "mimeTypes": ["text/*"] }` | the text files of that package |

**Package names.** A name has the form `@vendor/name`, in lower case. The resolver expands each package name
via the single-hop `satisfies`-graph: an installed extension X counts for
the name IFF `X.satisfies` contains it. NO transitive closure.
Without `mimeTypes`, a package name also takes the items its package marks as sensitive.

**File forms.** A form is a MIME type in lower case, without parameters.
`image/*` stands for the whole family; `*/*` is refused. `mimeTypes` needs at least one form. The form of an item is
the one of its stored file, so an item without a file never fits an entry with
`mimeTypes`.

- The slot offers only items with a recognized kind of content. An uploaded file
  that nothing has recognized is not offered, even when its form fits.
- An item of a type that a package marks `sensitivity: sensitive` fits an entry
  with `mimeTypes` only when the entry names that package in `artifact`, and no
  other package marks the item too. The same holds for an item to which a person or an agent gave
  a meaning of a package that marks any type. A package that `satisfies` the name is not enough.
  A mark also counts when another package owns the type, and when the claim that makes it is retired.
- An item of a type that the process has not registered does not fit an entry with `mimeTypes`.
  Its package is not installed, or the process is still starting. The log names the type.
- When an agent hands its choice on to an agent inside it and one of the two slots
  names a file form, both slots must name the same entries. Otherwise the install is refused.
- The page that assigns context for a scope lists by package. It offers nothing
  for an entry with `mimeTypes`; the choice for a run does.

### `selectionMode`

- `"interactive"` — the context-selection-agent opens the ContextSelector HITL
  renderer; a human picks from the resolved candidates.
- `"autonomous"` — the context-selection-agent resolves without a HITL gate. In
  `override` mode this collapses to the narrowest-tier ref; in
  `accumulate` mode it returns all matching refs.

### `resolutionMode`

- `"override"` — narrowest scope wins. The large language model (LLM) sees ONE ref (project
  beats org beats workspace). Used when specificity trumps generality
  (e.g. "ideal customer profile").
- `"accumulate"` — walk the ownership chain, return all matching refs
  ordered narrow → broad with a manifest tagging each by source scope.
  The LLM sees them as separate attached artifacts and reconciles
  itself. NO synthesis at the resolver layer. Used when broader context
  layers under narrower refinement (e.g. "brand voice").

### `minItems` / `maxItems`

`minItems` is a CALLER concern — the resolver returns what's eligible
without enforcing the floor. The context-selection-agent (autonomous) or the HITL
renderer (interactive) blocks the parent agent when `selectedRefs.length
< minItems`. It must not be above `maxItems`, and it is 0 or 1 when `resolutionMode` is
`"override"`.

`maxItems` is enforced at SELECTION time. Accumulate-mode truncates;
the HITL renderer disables unchecked checkboxes at-cap.

### `readableOnly`

Capability-registry gate. When `true`, the ContextSelector renderer will
filter the candidate set to refs whose representation MIME is readable by the
parent agent's LLM provider. Currently displayed as a UI badge only.

## Example: email-outreach offering context

```json
"metadata": {
  "cinatra": {
    "contextSlots": [
      {
        "slotId": "offeringContext",
        "acceptedArtifactExtensions": [
          "@cinatra-ai/marketing-icp-artifact",
          "@cinatra-ai/marketing-strategy-artifact",
          "@cinatra-ai/product-portfolio-artifact"
        ],
        "selectionMode": "interactive",
        "resolutionMode": "accumulate",
        "minItems": 0,
        "maxItems": 5,
        "readableOnly": true
      }
    ]
  }
}
```

The agent's prompt template substitutes the explicit `context-selection-agent`
FlowNode's `contextRefs` output (wired via a data-flow edge into the
consuming node's `contextSlotBindings` input — e.g.
`{{context_offeringContext.contextRefs}}` where
`context_offeringContext` is the FlowNode id) for the free-text context input.

## Resolver semantics

`resolveContextSlot(actor, slot, projectId?, installedExtensions)`
runs one Postgres query. When an entry has `mimeTypes`, it first reads which
file forms are stored in the organization.

1. **CTE `visible_objects`** — `objects` filtered by `org_id`, semantic
   artifact type, `deleted_at IS NULL`, the canonical
   `buildOwnershipFilter(actor)` visibility predicate, AND
   (when `projectId` is set) `visibility = "project:<projectId>"`,
   OR (when absent) `visibility NOT LIKE "project:%"`.

2. **Join `semantic_assertion`** filtered to
   `eligibility = "eligible"` AND
   `extension = ANY(<expandedAcceptedExtensions>)`, or to the conditions of
   an entry with `mimeTypes`.

3. **LATERAL join** to the latest `representation` revision per
   artifact (replay-safe pin at SELECT time).

Returns `ResolvedContextRef[]` with sourceScope derived from the
artifact's visibility column.

### Project refinement gates

The optional `projectId` arg fails closed when not present in
`actor.projectIds`. The resolver returns `[]` WITHOUT issuing the
query. Cross-project artifact disclosure is structurally impossible
through this path.

## Explicit context-selection-agent invocation (canonical)

> There is **no** transformer and **no** out-of-repo runtime patch. Wiring is
> an explicit, author-owned part of the agent's own OAS.

For **each** declared slot, the agent OAS must carry, in addition to
`metadata.cinatra.contextSlots[<slot>]`:

1. **`agentDependencies` entry** — `"@cinatra-ai/context-selection-agent":
   "^x.y.z"` in the agent **package's `package.json`** under
   `cinatra.agentDependencies` (the packument/semantic-manifest source
   the dep-resolver + agent-card read — NOT OAS
   `metadata.cinatra.agentDependencies`).
2. **An explicit `context-selection-agent` FlowNode** — one per slot — placed
   **before the first node that consumes the slot**. Conventionally
   named `context_<slotId>`.
3. **Control edge** — `context_<slotId>` → consuming node (the
   context-selection-agent FlowNode runs first).
4. **Data edges IN** to the context-selection-agent FlowNode (these are the
   context-selection-agent OAS input titles): `parentRunId`, `parentPackageName`,
   `slotId`, `projectId`.
5. **Data edge OUT**: the FlowNode's `contextRefs` output → the
   consuming node's `contextSlotBindings` input. This data edge is the
   binding contract; do not substitute a prompt-template-only reference
   for the explicit `contextSlotBindings` data edge.

**Invocation locality (binding rule):** child-local only. Each
context-using agent owns its own `context-selection-agent` FlowNode and its own
three-key audit pin. A parent orchestrator **must not** fan-out a single
context-selection-agent call to its children (fan-out couples the parent to child
internals and weakens per-agent audit semantics). A parent declares
`@cinatra-ai/context-selection-agent` in `agentDependencies` **only if the parent
itself declares `contextSlots`** — declaring it merely because a child
does is a transitive-declaration leak and is forbidden.

**Reference implementation:** `email-outreach-agent`
(`extensions/cinatra-ai/email-outreach-agent/cinatra/oas.json`) is the
canonical explicit-context-selection-agent OAS shape when it carries the
`@cinatra-ai/context-selection-agent` `package.json` `cinatra.agentDependencies`
entry, the explicit `context_offeringContext` FlowNode before the drafting
subflow, and the `contextRefs → contextSlotBindings` data edge. A repo-wide
regression test should assert that every agent OAS with a non-empty
`contextSlots` also carries the `@cinatra-ai/context-selection-agent`
`cinatra.agentDependencies` entry and a `context-selection-agent` FlowNode
before the slot consumer.

## `context_resolve` MCP primitive

Direct MCP invocation (for chat-driven flows that don't run through
the WayFlow (Cinatra's OAS Flow agent runtime)):

```
context_resolve(parentAgentOas, slotId, projectId?) → {
  slotId, resolutionMode, refs: ResolvedContextRef[]
}
```

The handler derives the installed-extension list SERVER-SIDE from
`objectTypeRegistry.listArtifacts()` (NEVER trusts caller-supplied
lists). It refuses a `contextSlots` list that breaks a rule of the slot schema.

## `run_context_selections` audit table

Every selection writes one append-only row pinning:

- `artifact_id` — the resource's artifact id
- `representation_revision_id` — the EXACT revision at selection time
- `semantic_assertion_id` — the EXACT classification at selection time
- `extension`, `source_scope`, `selected_by`, `selection_mode`

A correction is a NEW row, not a mutation (the table's BEFORE-trigger
raises on UPDATE OR DELETE). The three-key pin guarantees future
replays of the parent run resolve to the EXACT artifact version + the
EXACT extension classification — reclassifications cannot rewrite
history.

Triple-coherence validation runs BEFORE insert:
- representation belongs to (org, artifact_id)
- semantic_assertion belongs to (org, artifact_id)
- assertion's extension matches the audit row's extension
- artifact is live (not tombstoned, correct semantic-artifact type)

A coherent triple can't pin a stale or cross-artifact reference.

## ContextSelector HITL renderer

The interactive flow opens
`@cinatra-ai/context-selection-agent:context-selector` — a registered field
renderer that groups candidates by source scope (project → user →
team → org → workspace), enforces `maxItems` via disabled checkboxes
at-cap, and emits a structured `userResponse` JSON envelope:

```json
{
  "slotId": "offeringContext",
  "resolutionMode": "accumulate",
  "selectedRefs": [/* triple-pinned refs */]
}
```

The `userResponse` envelope rides through `review-task-actions.ts`
into the WayFlow resume — same channel the email-outreach setup-form
already uses.

## Adoption checklist

- [ ] Identify a slot you want to add (e.g. `voiceContext`).
- [ ] Pick `acceptedArtifactExtensions` (direct types, file forms, or both;
      satisfies-graph handles supertype matches automatically).
- [ ] Choose `resolutionMode` ("override" for one-winner; "accumulate"
      for layered context).
- [ ] Choose `selectionMode` ("interactive" for HITL; "autonomous" for
      no-pick).
- [ ] Set `minItems` / `maxItems` per UX expectation.
- [ ] Add the slot to your agent OAS `metadata.cinatra.contextSlots`.
- [ ] Add `@cinatra-ai/context-selection-agent` to the agent extension's
      `package.json` `cinatra.agentDependencies` map.
- [ ] Add an explicit `context-selection-agent` FlowNode (`context_<slotId>`)
      BEFORE the first slot-consuming node, with a control edge into the
      consumer and data edges (`parentRunId`/`parentPackageName`/
      `slotId`/`projectId` in; `contextRefs` out → consumer
      `contextSlotBindings`). Copy the `email-outreach-agent` reference
      shape when it carries the explicit FlowNode + edge topology.
      Child-local only — never an orchestrator fan-out.
- [ ] Bump the package version (`ensureAgentPackageFromGitFile` skips
      re-import without a version bump).
- [ ] Add a contract test pinning the slot shape (see
      `packages/extensions/src/__tests__/email-outreach-agent-context-slot.test.ts`
      for the pattern).
- [ ] Document in the agent's UAT / README.

## Cross-references

- `guides/developer/semantic-artifact-extensions.md` — authoring artifact extensions
- `references/platform/artifacts.md` — platform data model
- Working example: `extensions/cinatra-ai/email-outreach-agent/cinatra/oas.json`
  (see `metadata.cinatra.contextSlots`)
