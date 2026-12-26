# alandovskis

Agent skills in the open [Agent Skills](https://agentskills.io) format: each skill is `skills/<name>/SKILL.md`
with `name` and `description` frontmatter, plus optional `references/`. No runtime-specific frontmatter or tool
names, so any runtime that reads `SKILL.md` can use them. Thin manifests make it installable as a plugin.

## Skills

| Skill | Purpose |
|---|---|
| brd, prd, brd-to-prd | Requirements documents, published to Confluence |
| plan-prd, implement-prd | PRD → SDD/test plan/implementation plan → test-first implementation |
| prd-to-jira | Jira epic/stories from a PRD |
| issue-tracker | Jira (Atlassian MCP), GitHub Issues (`gh`) or Linear (Linear MCP), whichever the project uses |
| review-code | Code review through maintainability, efficiency, correctness, observability, scalability and security lenses, plus UX (accessibility, responsive, theming, via impeccable audit) for web UI |
| create-pr | Review with review-code, fix, write the pr-description, open the PR, watch CI, merge (or stop at an open, green PR when asked) |
| issue-flow | Entry point of the issue-to-deploy flow: takes a repo's GitHub issues through judging, implementing, evidence and a PR, then merges approved PRs and watches the deploy |
| issue-queue | Picks the next issue by the configured priority, within the caps (read-only) |
| issue-feasibility | Judges whether one issue can be built and exercised without a person, and labels it feasible, needs-review or needs-setup |
| pr-description | Writes the PR description as an evidence pack (behavior, proof, risk, unknowns, rollback, out of scope, reviewers); captures and reviews the proof |
| bilingual-apps | Apps are bilingual EN/FR: externalised strings, locale formatting, parity checks |
| web-stack | Web apps use Rust / WebAssembly |
| ci | Use GitHub Actions for CI/CD |
| design-doc | Write a design doc (objective, goals, SLOs, alternatives, open issues), reviewed with review-design-doc and fixed |
| review-design-doc | Review a design doc draft through clarity, conciseness and consistency subagents, leaving the text unedited |
| design-doc-confluence | Reverse-engineer design docs in Confluence wiki markup |

## Install

- **Claude Code**: add the repo as a marketplace, then install the plugin:
  `/plugin marketplace add alandovskis/ai-plugins` then `/plugin install alandovskis@alandovskis`.
  For local development, use `claude --plugin-dir ./alandovskis`.
- **Codex**: `.codex-plugin/plugin.json` points at `./skills/`.
- **Gemini CLI**: `gemini extensions install ./alandovskis` (skills auto-discovered from `skills/`).
- **Junie**: copy or symlink `alandovskis/skills/*` into the project's `.junie/skills/` directory (or the user's
  `~/.junie/skills/` directory). Junie reads the standard `SKILL.md` files directly; no Junie-specific manifest is
  required.
- **Anything else** (Cursor, Copilot, OpenCode, ...): copy or symlink `skills/*` into the runtime's skills directory.

## Development

`claude --plugin-dir ./alandovskis` loads the plugin from the checkout. The issue flow's scripts are written in
`issue-flow/*.ts`, and the compiled `.js` beside each is what runs: `tsc -p alandovskis` rebuilds them, after
`npm install --no-save --prefix alandovskis @types/node`. `bun test ./alandovskis/tests` runs their tests.

## Runtime requirements

**Context7 MCP** (`@upstash/context7-mcp`, run via `npx`; requires Node.js) is declared as a dependency for up-to-date library
documentation, replacing the former anti-hallucination skill. It is bundled in `.mcp.json` (Claude Code, Codex) and
`gemini-extension.json` (Gemini CLI). For other runtimes, add it to their MCP config.

Skills describe operations, not host tool names. The Confluence/Jira skills (brd, prd, brd-to-prd, plan-prd,
implement-prd, prd-to-jira) need an Atlassian MCP connector exposing `getAccessibleAtlassianResources`,
`getConfluencePage`, `createJiraIssue`, etc. `implement-prd` uses read-only
subagents where the runtime supports them, and can run them sequentially otherwise.

Evals: `evals/<skill>-<n>/` in the `claude plugin eval` format (see `AGENTS.md` at the repo root); every skill has
them.

Not included (Claude-specific, not skills): rules, routines, settings. The exceptions are the three agents in `agents/`
(`feasibility-judge`, `implementer`, `evidence-reviewer`, used by the issue flow), which other runtimes ignore.

## Issue-to-deploy flow: GitHub App setup

The `issue-flow` skill acts on GitHub as a GitHub App installation, not as you. Set the App up once:

1. Create a GitHub App (Settings > Developer settings > GitHub Apps). Give it these repository permissions:
   Contents, Pull requests and Issues: read and write; Actions and Checks: read. A change that touches
   `.github/workflows/` also needs Workflows: read and write, or its push is rejected.
2. Generate a private key for it and store the `.pem` outside any repository.
3. Install the App on the chosen repositories only. On each, protect the default branch with a rule that requires an
   approving review, so GitHub itself refuses a merge without one, whatever the flow does.
4. In each target repo, write `.github/issue-flow.json` (priority labels, label names, the App's ID, installation ID
   and key path, how to run the app, how to capture evidence, the deploy workflow). The schema is in
   [`issue-flow/config.md`](issue-flow/config.md); the skill validates it before it does anything else.
5. From inside the target repo, ask Claude to run the issue flow, which invokes the `issue-flow` skill.

How it behaves:

- The human decides at two points only: escalated issues, and PR approval. An approving review from an `OWNER`,
  `MEMBER` or `COLLABORATOR` who is neither a bot nor the PR's author is the approval; the flow then merges and
  watches the deploy.
- At most 3 PRs await review and at most 3 issues are being implemented at once.
- Evidence images and logs are pushed to the `issue-flow-evidence` branch, never to the PR branch. The PR links them as
  `https://github.com/<owner>/<repo>/raw/issue-flow-evidence/...`, which should render for viewers with access to the
  repo; this has not been checked on a private repo.
- `token-cli.js` is plain ESM with no `package.json` beside it, so Node must detect ESM syntax (20.19+ or 22.7+).

Accepted limits:

- Commits keep your local git identity; the App's bot is not named as author.
- The flow finds its own PRs by branch name (`issue/<n>-*`) and an author of type `Bot`, not by the App's login.
