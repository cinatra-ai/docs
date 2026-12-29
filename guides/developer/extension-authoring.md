# Extension authoring

This page is the cross-kind hub for building a Cinatra extension. It assumes the model and architecture from the [Extensions hub](../../references/platform/extensions.md) — read that first if you have not. Once authored, ship the extension with [Extension publishing](extension-publishing.md).

Cinatra extensions install on a running instance from the marketplace. When an admin selects an extension, the runtime records the canonical `installed_extension` manifest, verifies the extension's SDK ABI range and dependencies, materializes the extension into the runtime store, and activates it through the same contract as development. The host grants only approved SDK ports, then exposes the extension's surfaces without rebuilding or redeploying. (This also holds for an artifact extension's own `detail`/`preview` renderer from its `cinatra.artifact.ui` block, if it ships a signed renderer bundle that the host trusts: the host checks and loads it at run time, with no rebuild. Without such a bundle, or if the check fails — for example an unsigned bundle — the type still activates, but its view falls back to the generic view with a "requires rebuild" indicator until the extension is part of the base image build.)

**Authoring is per-kind — start with your kind.** An extension is exactly one of four kinds, and the kind decides how you author it: what payload you ship, whether you write a `register(ctx)` server entry at all, and which lifecycle the host runs. Only the connector kind is a code package with a host-port `register(ctx)` server entry; the other three are authored primarily as data — with one exception: an artifact extension may *optionally* ship a port-less `detail`/`preview` **renderer** (an RSC component) through its `cinatra.artifact.ui` block. This page covers the concerns common to all kinds and routes you to the dedicated per-kind guide.

---

## 1. Choose your kind

| Kind | Build it when you want to add… | `register(ctx)`? | Per-kind guide |
|---|---|---|---|
| **agent** | An OAS Flow agent — a role the platform can run. | No (declarative) | [Authoring agent extensions](../../references/platform/extension-kinds/authoring-agent-extensions.md) |
| **connector** | An integration to an external system, or a provider behind a capability facade. | **Yes** | [Authoring connector extensions](../../references/platform/extension-kinds/authoring-connector-extensions.md) |
| **artifact** | A semantic content type with matcher/authoring skills. | No (declarative) | [Authoring artifact extensions](../../references/platform/extension-kinds/authoring-artifact-extensions.md) |
| **skill** | One or more `SKILL.md` skills delivered to agents/the assistant. | No (payload-only) | [Authoring skill extensions](../../references/platform/extension-kinds/authoring-skill-extensions.md) |

> **The three declarative-kind authors do not go through connector mechanics.** If you are shipping an agent, artifact, or skill, **do not start from the `register(ctx)`/ports/migrations material** — that is connector-specific. Go straight to your kind's guide. The landing page that helps you choose and links every guide is [Extension kinds — choose your kind](../../references/platform/extension-kinds/).

`cinatra.kind` is singular (`"agent" | "connector" | "artifact" | "skill"`) and is the authoritative signal for lifecycle, dispatch, and discovery. The host refuses a package that declares any other kind, `workflow` included. The directory suffix (`<slug>-<kind>`) is a strong hint validated by the naming-conformance test, but the manifest wins on disagreement.

---

## 2. What every kind shares

Whatever your kind, the same cross-kind machinery applies. The per-kind guides reference back to these sections so you only learn them once.

### The package and its manifest files

An extension is a versioned, scoped npm-style package. The directory name equals the unscoped package name (1:1, kebab-case), with the kind at the end so the registry reads as a noun phrase: `extensions/<scope>/<slug>-<kind>/`. You author two things: the `package.json` `cinatra` block, and the kind payload (`cinatra/oas.json`, `skills/<slug>/SKILL.md`, the `artifact` descriptor block, or the connector's server entry). An agent also has a runtime marker, `.cinatra-published.json`. The host writes it into the agent's directory when it materializes the agent package; you do not author it, and publishing does not write it.

Author the manifest under the `package.json` `cinatra` block:

```jsonc
{
  "name": "@<scope>/<slug>-<kind>",
  "version": "0.1.0",
  "cinatra": {
    "apiVersion": "cinatra.ai/v1",
    "kind": "connector",
    "serverEntry": "./register",        // connector only — omit for payload-only kinds
    "sdkAbiRange": "^2",
    "requestedHostPorts": ["mcp", "settings", "authSession"],
    "dependencies": [ /* canonical cross-kind edges */ ]
  }
}
```

Shared manifest fields (`CinatraManifest`, `packages/sdk-extensions/src/manifest.ts`):

- **`kind`, `apiVersion`** — the identity fields every extension declares.
- **`sdkAbiRange`** — the SDK ABI range the extension was built against (`"^2"` requires any SDK ABI 2.x host). Build against the current `SDK_EXTENSIONS_ABI_VERSION` exported from `@cinatra-ai/sdk-extensions`. See [Declare `sdkAbiRange` for compatibility](#declare-sdkabirange-for-compatibility) for why this is an ABI **range**, not a cinatra app-version, and how it surfaces as a compatibility badge.
- **`dependencies`** — the canonical cross-kind dependency graph (below).

The kind-specific fields — `serverEntry`, `requestedHostPorts`, `uiSurface`, `devFixtures`, `devSetup` (the imperative dev-mode provisioning hook), `envOverrides` (manifest-declared env-first settings/secrets keys), `migrationsDir` — apply mostly to connectors and are covered in the [connector guide](../../references/platform/extension-kinds/authoring-connector-extensions.md). The full SDK ABI, the manifest shape, and the schema-migration contract live in [Extension SDK ABI and dependencies](../../references/platform/extension-sdk-abi-and-dependencies.md).

### Choose your package scope

The scope in your package name is the namespace of the instance that publishes the package. You set the namespace under **Administration → Instance**. Your own packages are named `@<namespace>/<slug>-<kind>`. A name that starts with `@cinatra-ai/` is a first-party package. The guides use such names as examples of the shape; use your own scope for your own packages.

- **Format.** A namespace has 2 to 39 characters: lowercase letters, digits and hyphens. It starts with a letter or a digit. (`src/lib/instance-namespace/__tests__/validator.test.ts`)
- **Reserved word.** The host refuses a namespace that contains `cinatra`. (`src/lib/instance-namespace/__tests__/validator.test.ts`)
- **Fixed after the first publish.** Once your instance has published an extension, the instance edit form refuses a new namespace. Choose the namespace before you publish. (`src/app/configuration/instance/__tests__/edit-vendor-frozen-refusal.test.ts`)
- **Agent source tool.** When you write an agent with `agent_source_write_files`, the host sets the `package.json` `name` to `@<namespace>/<slug>`. It replaces any other scope in the name you send. (`packages/agents/src/__tests__/agent-source-write-files-name-rescoping.test.ts`)
- **Dependencies.** An install accepts the dependencies of a package only from that package's own scope and from `@cinatra-ai`. A dependency in any other scope fails the install with the code `DEPENDENCY_SCOPE`. (`packages/registries/tests/scope.test.ts`, `src/lib/__tests__/extension-dependency-plan.test.ts`)
- **Naming check in the Cinatra source tree.** The naming test reads the `extensions/<scope>/<name>` folders of the Cinatra source repository. For an agent or artifact package there, it requires the `@cinatra-ai` scope. A connector package may use any scope. (`packages/extensions/src/__tests__/naming-conformance.test.ts`)

### `cinatra.dependencies` — capability-based, required vs optional

`cinatra.dependencies` is the canonical cross-kind dependency graph (`ExtensionDependency`, `packages/sdk-extensions/src/dependencies.ts`). Each edge declares a `packageName`, the depended-on `kind`, an `edgeType` (`runtime | install-time | peer`), a `versionConstraint`, and a `requirement` (`required | optional`):

- **`required`** — the capability cannot work without it. A missing package fails install/boot; an unconfigured-but-present connector fails run-start or opens a setup HITL.
- **`optional`** — a valid degraded path exists. Missing does not fail install/boot; the runtime records a skipped capability.

Declare dependencies **by capability, not by concrete provider** — an email-delivery agent depends on the email-send facade plus a rule requiring at least one concrete provider, not a hard Gmail pin. `versionConstraint` is `semver-range`, `exact`, or `git-ref`; declare `semver-range` or `exact` for an installable package (a `git-ref` edge is refused at install).

### Built artifacts — what you publish

**The package you publish ships a BUILT server entry.** This matters for the connector kind (the one kind with a `serverEntry`): the marketplace runtime store activates built, Node-importable JavaScript only, and a `.ts` source entry is refused at install. The scaffolded entry is already JavaScript. If you write TypeScript or use a library, you build the entry yourself: see [Build the server entry](#build-the-server-entry-connector-only). The full normative contract is [The runtime-store `serverEntry` contract](../../references/platform/extension-server-entry-artifact.md).

### The README contract

Every extension — every kind — ships a marketplace-ready `README.md` at its root: an end-user-facing, value-forward description in the register the marketplace renders. The structure is enforced by a CI gate. See [Extension README contract](../../references/platform/extension-readme.md).

### Declare `sdkAbiRange` for compatibility

Declare `sdkAbiRange` in the `package.json` `cinatra` block as an **SDK-ABI range** — the range of `@cinatra-ai/sdk-extensions` ABI majors your built extension is compatible with — **not** a cinatra app-version. Build against the current `SDK_EXTENSIONS_ABI_VERSION` exported from `@cinatra-ai/sdk-extensions` and declare the matching range (today that is `"^2"`, meaning "any SDK ABI 2.x host").

```jsonc
"cinatra": {
  "sdkAbiRange": "^2"      // any SDK ABI 2.x host — NOT a cinatra app-version
}
```

The instance compares the declared range against its own frozen SDK ABI in two places:

- **An install / activation gate.** A host outside the declared range refuses the install (and the loaders refuse to activate the code) before any durable state mutates.
- **A card badge.** The marketplace listing card and the detail header show a **3-state compatibility badge** derived locally on each instance from your declared range versus that instance's ABI:
  - **Compatible** (green) — the declared range admits this instance's ABI.
  - **Incompatible** (red) — the instance's ABI is outside the declared range (or the range is malformed; the verdict fails closed).
  - **Unknown** (neutral, never green) — the extension declared **no** `sdkAbiRange`. The badge cannot vouch for compatibility, so it never reads "Compatible" for an undeclared range.

Because an omitted range reads as the neutral **"Unknown"** badge rather than "Compatible", **declare `sdkAbiRange`** so installers see a definite verdict.

**Release independence.** Declaring an ABI **range** (e.g. `"^2"`) decouples your extension from the cinatra app-version: every cinatra release that stays within SDK ABI major 2 remains compatible with **no republish**. Only a deliberate SDK ABI **major** break (3.x) requires you to rebuild against the new SDK and bump the range. Do **not** pin a cinatra app-version into `sdkAbiRange` — that would force a needless republish on every release. The full ABI contract is [Extension SDK ABI and dependencies](../../references/platform/extension-sdk-abi-and-dependencies.md).

### Listing assets — icon, banner, and vendor logo

Beyond the README, an extension can ship branded **listing assets** (à la WordPress.org plugin assets) that the marketplace serves on its cards and detail view. All three are optional; an extension with none still renders with a sensible fallback.

- **Extension icon** — the small square image shown inside the coloured banner on the marketplace listing card.
- **Banner** — a wide image shown across the top of the extension's detail view header. When absent, the header falls back to a coloured accent panel.
- **Vendor logo** — the brand mark for the vendor (publisher). It is set once per vendor (see [Extension publishing](extension-publishing.md#listing-assets-at-publish-time)) and reused across that vendor's extensions.

**The card icon fallback chain.** The square icon tile on a listing card resolves the first available of: the extension's **icon → the vendor logo → the extension-type (kind) emblem**. So an extension with no icon of its own still shows the vendor's logo, and a vendor with no logo still shows the built-in kind emblem — the tile is never empty.

**Asset constraints.** Assets are uploaded to the marketplace and served as **sanitized hosted images** — the card model exposes a hosted URL plus the image's intrinsic dimensions, never the raw upload bytes and never an SVG blob:

- **Accepted formats: PNG, JPEG, WebP only.** **SVG is rejected.** The format is decided by sniffing the actual bytes, not the filename or declared content-type, and each stored asset is re-encoded (rasterized) so only pixel data is persisted — any markup or script smuggled into an image file is dropped.
- **Maximum size: 4 MiB** per asset.
- There are no fixed pixel dimensions; the stored intrinsic width/height are recorded and used for layout. Provide an icon that reads well as a small square and a banner sized for a wide header.

### Local validation and the conformance gates

Before publishing, satisfy the gates the platform holds every extension to. Several of them run only in the Cinatra source tree; from your own repository, run the [conformance check](#check).

- **`pnpm typecheck`** — the activation contract typechecks against the SDK.
- **Naming conformance** — directory == unscoped package name, kind-at-end, and the scope the kind allows in the Cinatra source tree (see [Choose your package scope](#choose-your-package-scope)).
- **README gate**, **License gate**, **Dev-fixtures gate** (if you declare `devFixtures`, the file is declarative data only).
- **Discovery conformance** — a new kind's reader facet must satisfy the golden discovery contract.
- **Manifest validity** — real port names, a supported `sdkAbiRange`, well-formed `dependencies` edges.

Beyond these author-time gates, the production loader applies a runtime trust check (tarball integrity + Ed25519 signature in the signature-required window). The IoC review contract every change is held to is in [Extension IoC safeguards](../../references/platform/extension-ioc-safeguards.md).

### Design conformance — extensions that ship UI

An extension whose UI is user-facing — a connector's setup page, or an agent/skill surface — must **adhere to the published Application Design references**. Always link the `docs.cinatra.ai/references/design/*` pages below, never a source or private repo:

- **[Application Design (design system)](https://docs.cinatra.ai/references/design/design-system.html)** — the palette, typography, and component reference every surface builds from.
- **[Extensions](https://docs.cinatra.ai/references/design/application-design-extensions.html)** — the marketplace card, detail-view, and installed-extensions patterns.
- **[Connectors](https://docs.cinatra.ai/references/design/application-design-connectors.html)** — the connector grid and setup page, including the single- and multi-connection layouts and additional config tabs.

Follow the referenced layout and interaction patterns for any surface you ship — tab order (a reserved Help tab, when present, always sits last) and the connection/status patterns. Design conformance is part of review.

---

## 3. From the scaffold to an installed package

These are the steps between `cinatra create-extension` and a package that an instance installs.

**Not yet released:** the templates described here are on the main branch of the command-line tool, not in its 0.1.8 release. A package scaffolded with 0.1.8 is laid out differently and can be refused at install. Until a newer release, run the tool from a clone of [cinatra-cli](https://github.com/cinatra-ai/cinatra-cli):

```bash
git clone https://github.com/cinatra-ai/cinatra-cli.git
cd cinatra-cli && npm ci
node bin/cinatra.mjs create-extension <kind> <name> --scope <scope> --dir <folder>
```

### Scaffold

```bash
cinatra create-extension <agent|connector|artifact|skill> <name> --scope <scope>
```

The tool adds the kind to the end of the name (`-skills` for a skill). Use your own scope. For a `skill` package the tool refuses a scope other than `@cinatra-ai` or one on its vendored list: scaffold it without `--scope`, then change `name` in `package.json` to your scope. `--assistant` adds an assistant declaration to an agent, and `--with-ui` adds a renderer to an artifact.

### Fill in your kind

- **agent** — in `cinatra/oas.json`, write the inputs, the outputs and the system prompt (the `data.system` field of the step that calls the model). The package holds no `SKILL.md`, because a `SKILL.md` installs only from a `skill` package. In the `cinatra` block of `package.json`, make `riskLevel`, `hasApprovalGates` and `toolAccess` match what the agent does, and keep the other fields the template sets.
- **assistant** (`--assistant`) — also edit `cinatra/config.json`. Its `skillBundle` names a skill after your package, and the scaffold does not create that skill: ship it as a `skill` package or change the list.
- **artifact** — describe your type in `cinatra.artifact.objectTypes` and the files it accepts in `cinatra.artifact.accepts`. Recognition of a file by its content needs a matcher skill in a separate `skill` package, which you name in the artifact's manifest and its dependencies: see [Authoring semantic artifact extensions](semantic-artifact-extensions.md).
- **skill** — write the `SKILL.md` under `skills/`. Keep the folder name and the `name` in its frontmatter equal.
- **connector** — write your provider in `register.mjs` and replace the capability id `example-capability`. List every host port you use in `cinatra.requestedHostPorts`, edit `cinatra.configSchema` and review `cinatra/config.json`. If the connector keeps no tables, remove `cinatra/migrations/` and `cinatra.migrationsDir`.

A package installs only when every `required` entry of `cinatra.dependencies` is installed.

### Check

The scaffolded repository calls the shared conformance check on each pull request and on each push to `main`. To run the same check locally, run this in a Cinatra checkout with its dependencies installed:

```bash
node scripts/extensions/conformance-gate.mjs --package <path-to-your-package>
```

A pass does not prove that an instance accepts the package: the install runs gates of its own.

### Build the server entry (connector only)

The scaffolded entry, `register.mjs`, is plain JavaScript and imports no library, so `npm pack` on the folder is enough. An instance refuses a TypeScript entry and never runs `npm install` for a package (`src/lib/extension-package-store.ts`), so every library your entry imports must be inside the built entry. The builder of Cinatra puts libraries into the entry only when the entry is a TypeScript source file. It does not bundle a `.mjs` entry: it stops with an error when that entry imports a library, and an instance refuses a pack of the folder that lists the library under `dependencies`.

To use a library, or to write TypeScript, change the entry to a source file:

1. Move `register.mjs` to `src/register.ts`.
2. In `package.json`, set `main` and both `exports` entries (`.` and `./register`) to `./src/register.ts`, and set `files` to `["src", "cinatra"]`. Keep `cinatra.serverEntry` as `./register`.
3. In `tsconfig.json`, set `include` to `["src/**/*.ts"]`.
4. Run `npm install <library>` in the package folder, so that the library is listed under `dependencies` and present in `node_modules`.
5. In a Cinatra checkout with its dependencies installed, build, then pack the output folder:

```bash
node scripts/extensions/build-server-entry.mjs <path-to-your-package> --out <out-folder>
cd <out-folder> && npm pack
```

The builder writes a `register.mjs` that holds the library into the output folder, points `cinatra.serverEntry` at it and removes `dependencies`. Import `@cinatra-ai/*` packages for types only, and reach the host through `ctx`.

### Pack and sign

```bash
npm pack
```

For a connector that you built, pack the output folder, as above. `cinatra extensions submit <tarball.tgz>` sends the package to the marketplace for review. It needs a marketplace vendor token in `CINATRA_MARKETPLACE_VENDOR_TOKEN`. You do not sign your package, and this command does not sign it; a signature, when present, is attached by the marketplace publish channel. An instance trusts it only with the matching public key. See [Extension signing](extension-publishing.md#extension-signing-and-the-activation-trust-root).

The scaffolded `release.yml` builds, packs and submits on a GitHub release tagged `v<version>`. It passes its secrets with `secrets: inherit`, which GitHub applies only when the calling repository is in the same organization or enterprise as the shared workflow. From another organization, use the commands above.

### Install

| Road | What an outside author gets |
|---|---|
| **Marketplace** — submit, review, then an admin installs it | A package with a signature the instance trusts installs (`src/lib/__tests__/scaffolded-extension-install.test.ts`). By default an instance refuses an unsigned package from the marketplace (`src/lib/__tests__/extension-trust-config.test.ts`), whatever its kind (`src/lib/extension-install-pipeline.ts`). |
| **Upload Extension** (`/configuration/extensions/upload`) — a ZIP file or a public GitHub repository | The package is unsigned. An agent, artifact or skill installs, and the install imports no code from it. A connector can install and run too, but it gets no host port by itself (see below). (`src/lib/__tests__/extension-install-supplied-pipeline.test.ts`, `src/lib/__tests__/extension-install-repository-supplied-pipeline.test.ts`) |
| **The instance's own registry** | Takes, unsigned, only a package under the instance's own scope that this instance published itself. (`src/lib/__tests__/extension-install-untrusted-abort.test.ts`, `src/lib/__tests__/extension-trust.test.ts`) |
| **The chat assistant** — agents only | The proposal is built and published, unsigned, to the instance's own registry under the instance's scope. It installs when an administrator approves it and chooses who may use it. (`packages/agents/src/__tests__/agent-creation-request-handlers.test.ts`, `packages/agents/src/__tests__/agent-creation-approval-scope.integration.test.ts`) See [Creating agents in chat](../user/creating-agents-in-chat.md). |

**An unsigned connector as scaffolded is refused.** Where an unsigned package is trusted (the upload road, the instance's own registry, or `CINATRA_EXTENSION_ALLOW_UNSIGNED_BOOTSTRAP=true`), it still gets no host port without an admin approval, so a first install fails when `register(ctx)` uses one. A package that declares `cinatra.migrationsDir` also needs a verified signature (`src/lib/extension-install-pipeline.ts`). A signed connector with the scaffolded migrations folder installs.

The install test of Cinatra scaffolds each kind and runs the install pipeline on it (`src/lib/__tests__/scaffolded-extension-install.test.ts`). It stands in the registry and the database, so it is not a test on a running instance, and it does not cover the upload road or the instance's own registry.

---

## 4. Go to your kind's guide

Now follow the dedicated guide for what you are building:

- **agent** → [Authoring agent extensions](../../references/platform/extension-kinds/authoring-agent-extensions.md) (routes to [Developing agents](developing-agents.md) and [Agent packaging](../../references/platform/agent-packaging.md))
- **connector** → [Authoring connector extensions](../../references/platform/extension-kinds/authoring-connector-extensions.md) — the `register(ctx)` server entry, host ports, UI surfaces, and schema migrations
- **artifact** → [Authoring artifact extensions](../../references/platform/extension-kinds/authoring-artifact-extensions.md) (routes to [Authoring semantic artifact extensions](semantic-artifact-extensions.md))
- **skill** → [Authoring skill extensions](../../references/platform/extension-kinds/authoring-skill-extensions.md)

---

## Where to go next

- Choose your kind: [Extension kinds — choose your kind](../../references/platform/extension-kinds/)
- Ship the authored extension: [Extension publishing](extension-publishing.md)
- The model and runtime architecture: [Extensions hub](../../references/platform/extensions.md)
- The host-port grant/permission model: [Extension permissions](../../references/platform/extension-permissions.md)
- The TypeScript package conventions: [Building packages](building-packages.md)

Back to the [Developer Guide](README.md).
