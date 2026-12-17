# Review Guidelines

Review contract for `protoc-gen-workato`, covering human reviews, AI review tools, and
PR self-review. Aligned with
[RFC131](https://safetyculture.atlassian.net/wiki/spaces/ENG/pages/5487952167) and
[RFC66](https://safetyculture.atlassian.net/wiki/spaces/ENG/pages/2881716914).

## Review Contract

- AI-assisted and human-written code meet the same standards. Review the change, not the
  author or tool that produced it.
- The PR author is responsible for addressing and resolving all CodeRabbit comments
  before merge. Reply to incorrect findings instead of silently resolving them.
- Human approval from a code owner is required. AI review is advisory: no AI reviewer
  approves or merges, and no low-risk verdict replaces human approval.
- Treat AI findings as untrusted suggestions: verify against the codebase before acting.
  Never paste secrets or credentials into review comments or PR context.

## Repository Shape

- A Go protoc plugin that generates Workato connectors from protos. Entry points are
  `cmd/protoc-gen-workato` and `generate_workato_connector.go`.
- Generation logic is in `template/`; Ruby output templates are in `templates/`
  (`*.tmpl.rb`).
- `s12/protobuf/workato/annotations.proto` defines the Workato options that other
  repositories use in their protos. `extensions/` holds the transformers that read
  those options (and the `google.api` and `openapiv2` ones) into the generator.
- `fixtures/` holds the test proto, its built image (`image.bin`) and a connector
  template. `.snapshots/` holds the expected generator output.
- Go tests: `go test ./...`. Lint: `pre-commit run -a`. CI is GitHub Actions
  (`.github/workflows/tests.yml`, `.github/workflows/security-scan.yml`).

## Invariants To Protect

### Generated Connector Output Is A Contract

- The connector Ruby generated into Workato is consumed by Workato. A change in
  `.snapshots/TestGenerateWorkatoConnector` means the generated output changed.
- Every snapshot diff must be intentional and explained in the PR description. Check
  that the diff matches the code and template change, and flag incidental changes such
  as reordering, whitespace or renamed identifiers.
- A change in `template/` or `templates/` with no snapshot diff should be justified
  (for example, behaviour not covered by the fixture).

### Plugin Options Stay Backward Compatible

- The options in `s12/protobuf/workato/annotations.proto`, and the transformers in
  `extensions/`, are used by protos in other repositories that this repo cannot see.
- Do not remove, rename, renumber or retype options or fields, or change what an
  existing option means. Add new fields instead and keep old behaviour as the default.
- A deprecation must keep working (see `excluded`, deprecated in favour of
  `google.api.method_visibility`).
- A breaking change needs a stated plan for dependent repositories.

### Fixtures Cover New Generator Behaviour

- New generator behaviour needs a fixture in `fixtures/tasks.proto` and a snapshot
  that exercises it. Bug fixes need a regression case.
- Fixture changes require rebuilding `fixtures/image.bin` (`buf build -o
  fixtures/image.bin`) and the Go output; check they match the proto.
- Do not delete or weaken tests, or update snapshots with
  `UPDATE_SNAPSHOTS=true` to make a failing test pass without understanding why.

### Code Quality And Security

- Wrap errors with context using `%w`; do not use panic for normal errors.
- No new dependencies without checking license, security and existing conventions.
- Never commit secrets, credentials or tokens. The Trufflehog scan is a backstop, not
  a substitute for review.

## High-Risk Paths

These paths need a human SME review even when CI and AI checks pass. They are the
narrowest paths that carry the risk; do not broaden them.

| Path | Why it needs a human SME |
| --- | --- |
| `extensions/**` | Transformers that expose plugin options to the generator; consumed through protos in other repositories, so compatibility cannot be checked here. |
| `s12/protobuf/workato/annotations.proto` | The public Workato option contract. Generated Go in the same folder must match it. |
| `.snapshots/**` | Expected connector output, a contract with Workato. A reviewer must confirm each diff matches intent. |
| `.github/workflows/**` | CI and the secret scan are the deterministic gate; changes can weaken it. |
| `.github/CODEOWNERS`, `REVIEW.md`, `.coderabbit.yaml`, `.github/PULL_REQUEST_TEMPLATE.md` | Review controls. Changes alter who approves and what is checked. |
| `CLAUDE.md`, `.claude/**`, `.mcp.json` | Agent configuration, which steers what coding agents do. |

## What Not To Flag

- Formatting, import order and style that `golangci-lint`, `yamllint` and `pre-commit`
  already own (`.golangci.yml`, `.pre-commit-config.yaml`).
- Generated code: `*.pb.go` (`fixtures/tasks.pb.go`,
  `s12/protobuf/workato/annotations.pb.go`) and `fixtures/image.bin`. Check them against
  their `.proto` source instead of reviewing the generated lines.
- Line-by-line style in `.snapshots/`. Review the diff for intent, not formatting.
- Broad refactors or ideas outside the PR's scope; prefer a follow-up ticket.
- Legacy untouched code unless the diff makes it unsafe.

Prefer actionable findings with `file:line`, a concrete failure mode and a suggested
fix. Mark critical issues (breaking option changes, wrong connector output, secrets)
clearly from non-blocking suggestions.

## PR Expectations

- Keep PRs small and scoped. Split large changes into incremental PRs.
- Use the Jira key in the branch and PR title and follow
  `.github/PULL_REQUEST_TEMPLATE.md`.
- Include testing evidence (commands and results) and explain every `.snapshots/` diff.
- Mark ready for review only after self-review, AI review and the build pass.

## AI Review Workflow

- **CodeRabbit** auto-reviews non-draft PRs using the org config plus this `REVIEW.md`
  (see `.coderabbit.yaml`). It does not review drafts: use `@coderabbitai review` on a
  draft, `@coderabbitai configuration` to check the effective config, and
  `@coderabbitai resume` if reviews pause. Reply to incorrect findings and resolve
  threads.
- **Local self-review**: before opening or updating a PR, review the diff against the
  invariants and high-risk paths in this file and run CodeRabbit CLI or the editor
  extension if available. Fix findings before asking for human review. Coding agents do
  this too (see `CLAUDE.md`).
- Bot summary comments are issue comments, not review threads. The author and reviewer
  confirm they were addressed; review threads must be resolved before merge.
- AI checks stay advisory. Human code-owner approval and deterministic CI are the gate.

## Human Review Expectations

- Aim to give a first review within 24 hours. Opinions and nitpicks are non-blocking.
- Focus on design, backward compatibility, snapshot intent, test coverage and
  complexity. Pass to an SME if you are not qualified to review.
- Verify that AI review comments were addressed or explicitly rebutted; do not approve a
  PR that bypasses required checks.
