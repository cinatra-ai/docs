# Authoring workflow extensions

The workflow kind is retired. The host installs no workflow package, and a package that declares `cinatra.kind: "workflow"` is refused. You cannot author a new workflow extension.

Use one of the four live kinds instead:

- **A multi-step process** that runs agents and asks a person to approve a step is an **agent**. Write it as a flow with steps and gates. See [Authoring agent extensions](authoring-agent-extensions.md).
- **A ready-made dashboard** is shipped by an **artifact** extension. It declares the dashboard in the `cinatra.dashboardContribution` block of its `package.json`, and the artifact kind is the only kind that can carry it. See [Authoring artifact extensions](authoring-artifact-extensions.md).

The package shape, the manifest, the dependency graph and the README contract are the same for every kind. See the [Extension authoring hub](../../../guides/developer/extension-authoring.md). Ship through [Extension publishing](../../../guides/developer/extension-publishing.md).

## See also

- [Extension kinds — choose your kind](./)
- [Extensions hub](../extensions.md)
