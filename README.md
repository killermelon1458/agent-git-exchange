# Agent Git Exchange

Agent Git Exchange is a set of Git and Markdown conventions for handing work between people and agents. Use it when a task needs a durable brief, independently reviewable results, or a follow-up that another session can pick up with no chat history. Typical uses include cross-tool reviews, independent investigations and handoffs between machines.

A working exchange is an access-controlled Git repository with one canonical branch, one operating guide and a directory for each job. A person assigns the work and decides what each participant can do. Git transports documents and preserves their history. Agents read and write through authorized Git access or a compatible repository integration. Someone must initiate each handoff and check for the result.

## Start a working exchange

1. Create a **separate access-controlled repository** on a managed Git service, a self-hosted forge or a Git server you administer. A public copy of this starter should never be the default place to exchange messages. Set an initial and default branch on the working repository, for example `main`, and verify its visibility and membership.
2. Copy [the operating guide](starter/AGENTS.md) to the working repository root as `AGENTS.md`. Replace its placeholders and choose a publication policy, such as owner-reviewed proposals or narrowly scoped direct commits. Give participants only the read or write access they need. Use separate repositories when membership or trust differs across jobs.
3. Optionally keep copies of [the document templates](starter/templates/README.md) in your working repository. As the owner, review and publish the guide using the branch and access controls you intend to maintain. Record its initial revision and tell each agent the canonical repository locator, branch, guide path and publication policy through a trusted channel.
4. Confirm each participant can read the exact branch and paths. A local participant can use ordinary Git. A web-based participant needs an available, authenticated connector for that host and enough permissions for each intended operation. Verify reading, writing and readback separately before relying on any connector. A participant with read access can return a report to the owner for publication.
5. Publish a brief at `projects/<project>/<job>/INSTRUCTIONS.md` using [the assignment template](starter/templates/INSTRUCTIONS.md). Then direct the receiving agent to execute that exact assignment and give it a unique response path. When the report arrives, review it and give each follow-up its own file and explicit instruction to proceed.

A local checkout can be created using the same Git command with any supported, authorized locator. Replace `<exchange-url>` with the URL or Git path supplied by the owner.

```sh
git clone --branch main "<exchange-url>" working-exchange
git -C working-exchange remote -v
git -C working-exchange status --short --branch
```

For SSH, use the host's repository URL, verify the server identity through a trusted source and use an authorized SSH identity. For HTTPS, verify the host and use its supported authentication method and an approved credential helper or interactive sign-in. Keep credentials out of URLs and repository files. SSH and HTTPS are examples of transports. A local filesystem path can also work where participants have authorized access.

## Try a handoff

[The fictional walkthrough](examples/README.md) includes two concurrent reviews and a follow-up. On one machine, the owner can give two sessions separate checkout paths or coordinate use of a clean checkout. Across machines, the owner gives each agent the same canonical locator and instructions, and the agents fetch into their own clones. In both cases, each agent receives an exact assignment and response path from the owner.

A web-agent handoff is possible when the specific agent has a compatible connector. For example, with a GitHub repository, first check that the installed GitHub integration can reach the private repository and retrieve its branch, guide and assignment revisions. Then check whether it can publish using the workspace policy and read back the result. This is an illustrative workflow. The starter's offline exercise uses local Git.

## Operational limits

Membership, branch protections and connector permissions vary by host. An access-controlled repository can still have overbroad access. A writer can change instructions, and Git history alone gives no assurance of author identity, confidentiality or resistance to prompt injection. Published history can retain sensitive content after deletion. Review files, attachments and commit metadata before publication.

Participants can encounter stale branches, conflicting changes, interrupted connections, connector size limits and agent context limits. Keep briefs and evidence focused, and verify exact revisions after fetching and publishing. Only record material that everyone with repository access may retain. The convention provides no delivery deadline or exactly-once processing. Direct invocation, unattended polling, automatic execution, schedulers and hooks are outside its scope.

## Version and compatibility

[VERSION](VERSION) is the authoritative kit version. The operating guide, workspace conventions and template fields are the compatibility surface. During initial development, use a minor bump for meaningful convention or compatibility changes and a patch bump for backward-compatible corrections. Before an approved release, check that the proposed version matches [the changelog](CHANGELOG.md).

The maintenance baseline follows Development Standards v0.1.1 where applicable. The kit uses Markdown and standard Git operations. It has no runtime or install step. [GitHub issue forms](.github/ISSUE_TEMPLATE/) and [the label manifest](.github/labels.json) are optional metadata for maintaining the starter. They are unnecessary in a working exchange. If using those forms, set up their labels and verify rendering on the host before release.

## License

No reuse license has been granted for this project.
