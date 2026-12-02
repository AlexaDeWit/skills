# Skills

Personal agent skills, one directory per skill with a `SKILL.md`, following the
[Agent Skills](https://agentskills.io/specification) standard.

## How these are used

This repository is the single management home for personal skills. `~/.claude/skills` and
`~/.config/opencode/skills` are symlinks to this clone. Codex uses one symlink per skill under
`~/.codex/skills`, beside its own system skills. Personal skills override same-named project
skills, so each skill stays project-agnostic and defers to the project's own documents
(CONTRIBUTING, testing docs, orchestration reference) for concrete facts: build targets, gating
job names, review requirements.

To add a skill: create `<skill-name>/SKILL.md`, add its Codex symlink, and commit. The directory
links make it live in new Claude Code and OpenCode sessions.

A skill may carry supplemental files beside its `SKILL.md` for procedure that several skills share,
or for detail that would crowd the instruction file. Link to one by relative path, as
`orchestrate-implementation/ci-gate.md` and `orchestrate-implementation/host-limits.md` are each
linked from three skills.

## Skills

- `adopt-orchestration`: onboard a repository to the orchestration process by auditing it
  against the contract the other skills defer to.
- `design-agent-workflow`: design a large multi-agent workflow before writing its script: the
  ownership shape, the control, verification through remote CI, lanes, models, and the brief.
- `execute-runbook`: execute a project-local runbook step by step, stopping at the steps a
  human must own.
- `implement-ticket`: the current agent builds one ticket, then drives its review and CI to a
  ready pull request.
- `open-pull-request`: commit and PR procedure (signing, DCO, trailers, draft flow).
- `orchestrate-implementation`: a team-lead loop for dispatching implementation or coordinating
  multiple tickets in parallel while the current agent stays at the strategy level.
- `orientation`: bootstrap a cold task session by retrieval, not ingestion.
- `resume-orchestration`: restore the team-lead seat after compaction or restart.
- `run-decision-queue`: put open points to the owner one at a time, each with context and one
  recommendation, and record each ruling before the next.

## Origin

Ported on 2026-08-29 from the [Écluse](https://github.com/AlexaDeWit/npm-secure-proxy)
repository, then made project-agnostic. The Écluse-specific facts the originals carried now
live in that repository's own documents.
