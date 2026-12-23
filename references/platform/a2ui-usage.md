# A2UI Usage in Cinatra

## Overview

Agent-to-UI (A2UI) is a declarative format for user interface surfaces. Cinatra uses it to draw the steps in which an agent asks a person for input. The agent declares what a step asks, core builds the surface from that declaration, and core's own components draw it. An agent ships no screen component and names no renderer for a step.

| Layer | Role |
|-------|------|
| **Agent-User Interaction Protocol (AG-UI)** | The events of a run, among them the `INTERRUPT` of a paused step |
| **A2UI** | The surface of a paused step: its components and its data |

Core uses the A2UI 1.0 message format (`packages/agent-ui-protocol/src/a2ui-messages.ts`).

---

## How a step reaches the screen

```
The run pauses at a step
  └─ the pause handler reads the step's declaration
       ├─ AgUiAdapter → INTERRUPT event
       └─ A2UiAdapter → createSurface, updateComponents, updateDataModel
             └─ the run's event stream → surface reader → surface renderer
```

- The pause handler is `handleWayflowTaskState` in `packages/agents/src/execution.ts`. It gives the pause to both adapters through `DualAdapterDispatch`.
- The adapter is `A2UiAdapter` in `packages/agent-ui-protocol/src/a2ui-adapter.ts`. It publishes the messages of a surface in order.
- The browser receives the messages on the run's stream as the server-sent event `a2ui`.
- The surface reader, `readA2UiSurface` in `packages/agent-ui-protocol/src/a2ui-surface-reader.ts`, checks the messages. It accepts only the components of the catalogue. A surface with anything else is not drawn in part: the person sees one line that says the view could not be rendered.
- The surface renderer, `packages/agents/src/a2ui-surface-renderer.tsx`, draws the accepted components.

A review step does not take this road. See [Review](#review).

---

## The three declarations

A step that asks a person is an `InputMessageNode` in the root flow of `cinatra/oas.json`. It carries `requiresApproval: true` and one of these declarations under `metadata.cinatra`:

| The step asks for | Declaration | What core draws |
|---|---|---|
| A review of artifacts | `artifactReview.targetsInput` | Core's review card |
| A choice from a list | `choice`, with `surfaceGateInputs: true` | A choice surface |
| A form | `inputMessageSchema` | A form surface when the form asks a decision, otherwise the generic schema form |

### Review

`targetsInput` names the run input that holds the artifacts to review. Its value is a list of objects with an `artifactId` and a `representationRevisionId`.

```json
{
  "requiresApproval": true,
  "artifactReview": { "targetsInput": "review_targets" }
}
```

The pause raises the review and hands on a reference to it. Core's review card draws the artifact and the decision. The step publishes no A2UI surface.

### Choice

```json
{
  "requiresApproval": true,
  "surfaceGateInputs": true,
  "choice": {
    "rowsFrom": "candidates",
    "selection": "one",
    "minSelected": 1,
    "question": "Which one?",
    "submitLabel": "Use it",
    "emptyText": "There is nothing to choose from.",
    "errorText": "The list cannot be read."
  }
}
```

| Key | Meaning |
|---|---|
| `rowsFrom` | The input of the step that holds the rows. Each row is `{ "id", "title", "detail" }`. `detail` is optional. Each `id` occurs once. |
| `selection` | `one` or `several`. |
| `minSelected` | The fewest rows the person must pick. At most 1 when `selection` is `one`. |
| `question` | The text above the rows. |
| `submitLabel` | The label of the surface's submit button. The step card on the run page draws its own **Continue** in place of that button. |
| `emptyText` | The text for an empty list. |
| `errorText` | The text for a value that is not a list of rows, and for a list with fewer rows than `minSelected`. |
| `retryValue` | Optional. The answer that asks the flow to read the list again. With it, a list that cannot be read offers **Try again**. The compiler checks that the flow leads that answer back to the step. |

The compiler refuses any other key. It also refuses a choice on a step that is not in the root flow's own `nodes`, on a step without `surfaceGateInputs: true`, and on a step that declares a review.

### Form

`inputMessageSchema` is a JSON Schema object with one property per field.

```json
{
  "requiresApproval": true,
  "inputMessageSchema": {
    "type": "object",
    "title": "Publish",
    "properties": {
      "when": {
        "type": "string",
        "title": "When?",
        "x-required": true,
        "oneOf": [
          { "const": "now", "title": "Now" },
          { "const": "later", "title": "Later" }
        ]
      },
      "note": { "type": "string", "title": "Note", "format": "multiline" }
    },
    "required": ["when"]
  }
}
```

A form surface can hold these fields:

| Field | Declaration |
|---|---|
| Short text | `"type": "string"` |
| Long text | `"type": "string"` with `"format": "multiline"` |
| Yes or no | `"type": "boolean"`, when the step gives the field a value |
| Read-only fact | `"type": "string"` with `"readOnly": true`; it shows the text the step gives it |
| Decision | `"type": "string"` with `"x-required": true`, listed in `required`, and its answers as `oneOf`, each exactly `{ "const", "title" }`; at most one per form |

Two limits decide which form the person sees:

- **A yes/no field needs a value.** When the step gives a `boolean` field neither `true` nor `false`, core builds no form surface. The generic schema form draws the whole step.
- **The form surface takes over only for a decision.** A form that asks no decision is drawn by the generic schema form.

A field outside the table, for example a number, also leaves the whole step to the generic schema form. The rule is `readSchemaFieldGateForm` in `packages/agents/src/hitl-gate-submit.ts`.

---

## The component catalogue

`A2UI_SURFACE_CATALOGUE` in `packages/agent-ui-protocol/src/a2ui-surface-reader.ts` declares the components a surface can use. Its default part has seven:

| Component | Use |
|---|---|
| `Column` | Places its children one below the other |
| `Text` | A text, as `body` or `caption` |
| `ChoicePicker` | One pick or several picks from a list |
| `Button` | Sends the answer |
| `CheckBox` | A yes/no field |
| `TextField` | Short text, long text or a number |
| `DateTimeInput` | A date |

Its `custom` part is empty. An agent does not name these components: core chooses them from the declaration. Core's choice and form surfaces use all of them except `DateTimeInput`.

---

## Surface lifecycle

- The surface of a paused step has the id `<run id>:hitl:<review task id>`.
- When the same adapter publishes a surface again, it leaves out the second `createSurface` and publishes the updates only.
- The end of the run ends every surface of the run in the browser.
- A message above the byte bound is not published. A choice then shows its `errorText`, and a form falls back to the generic schema form.

---

## Inputs before the run starts

The required inputs of an agent are not step screens. Core asks for a missing one before the flow starts and draws it with the generic schema form. See [Collecting user inputs](../../guides/developer/agent-development.md#collecting-user-inputs--ag-ui-interrupt-pattern).
