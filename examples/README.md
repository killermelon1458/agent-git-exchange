# Fictional handoff

Mira owns a private working exchange and wants an independent terminology review of three fictional field-guide entries. She has adopted direct publication to `main` for named job documents and permits ordinary merges of independent, disjoint changes. She copies the [operating guide](../starter/AGENTS.md), fills in the workspace settings and publishes the [assignment](projects/field-guide/terminology-review/INSTRUCTIONS.md).

Mira gives each participant the canonical locator and guide, then sends a task prompt through a trusted channel. For example:

> Use our working exchange on main. Read its current root AGENTS.md. Execute projects/field-guide/terminology-review/INSTRUCTIONS.md as the consistency reviewer and publish your report to projects/field-guide/terminology-review/responses/consistency.md. Apply the scope in the brief.

She separately directs the readability reviewer to the same assignment with the readability role and a different response path. They start from the same canonical state in separate clones. The consistency reviewer [publishes the first report](projects/field-guide/terminology-review/responses/consistency.md). The readability reviewer [publishes the second report](projects/field-guide/terminology-review/responses/readability.md) after independently reviewing the divergence, confirming the guide is current and confirming the paths are disjoint. Both results remain available on the canonical branch.

Mira reads both reports, publishes a [targeted follow-up](projects/field-guide/terminology-review/followups/01-reconcile-wording.md), and explicitly assigns it to the consistency reviewer. The reviewer publishes the [wording proposal](projects/field-guide/terminology-review/responses/wording-proposal.md) at the new path. Mira reads back the proposal from the canonical branch and decides whether to adopt it.

The example documents use descriptive revision references for readability. In a real exchange, use the exact source commit or file blob and verified guide blob in each response. A report can name its own response path and describe readback in the handoff message after publishing. It does not need to contain its own commit ID.
