# Agent instructions

`protoc-gen-workato` is a Go protoc plugin that generates Workato connectors from protos.

## Before opening a PR

Review your own change against [REVIEW.md](REVIEW.md): the invariants, the high-risk
paths and the AI review workflow. Fill in `.github/PULL_REQUEST_TEMPLATE.md`, including
the AI self-review block.

## Checks

- `go test ./...`
- `pre-commit run -a` (yamllint, golangci-lint, whitespace)
- Snapshot changes: `UPDATE_SNAPSHOTS=true go test -v -run TestGenerateWorkatoConnector`,
  then explain every `.snapshots/` diff in the PR.

## Rules

- Never approve, merge or enable auto-merge on your own PR.
- Do not weaken `REVIEW.md`, `.coderabbit.yaml`, CODEOWNERS or CI without being asked.
