# Host limits

How to verify a change locally without starving the host. `orchestrate-implementation`,
`implement-ticket`, and `design-agent-workflow` defer here. When the project defines its own host
limits (see the host-limits row in `adopt-orchestration`), the project wins on any conflict. This
file is the default when it has none.

## Heavy tiers

A heavy tier takes minutes of CPU and gigabytes of memory, so two of them on one host at the same
time starve each other. Five concurrent `nix flake check` runs on one 8-core laptop ran for 1.5 to
3 hours each, and only one of them finished. Treat each of these as heavy:

- A cold or full build of a workspace. Each worktree usually has its own build directory
  (`target/` for Cargo), so the first build in a new worktree is cold. A shared
  `CARGO_TARGET_DIR` avoids the cold build, but then the worktrees wait on one lock.
- A lint or check that compiles. `cargo check` and `cargo clippy` type-check every crate in the
  graph, so they count as builds, not lints.
- An instrumented build, such as coverage with `cargo llvm-cov`, which compiles every dependency
  again.
- `nix flake check`, which builds every check that the flake defines and the Nix store does not
  already hold. In a Rust flake that is usually the formatter, clippy, the tests, and coverage, so
  one run compiles the workspace several times.
- A container-backed suite. Concurrent runs also leave orphaned containers.

## The no-build floor

The floor is what an agent runs on a shared host:

- a lint that does not compile, on the changed files, then a fix for what it reports. Rust has no
  such lint, so a Rust floor has only the next two items.
- a focused test of one crate whose dependencies are already built, such as `cargo test -p <crate>`
  in a worktree with a warm `target/`. A test that must first build the dependencies is a heavy
  tier.
- the formatter, last

The PR's CI runs everything else. A multi-agent workflow sizes its compiling lanes to the host
instead, per section 5 of `design-agent-workflow`.

## Choose the mode

The host is shared when two or more agents verify at the same time, in any worktree or session,
or when another heavy tier already runs. Right before you start each heavy tier, fix rounds
included, look for one:

```sh
pgrep -lf '[c]argo (build|check|clippy|test|nextest|llvm-cov)'
pgrep -lf '[n]ix(-build| (.* )?(flake check|build))'
docker ps
```

Any line that `pgrep` prints is a running build. The brackets stop `pgrep` from matching the shell
that runs it. In the `docker ps` output, only a container that a test suite started counts, not a
long-running service. The check sees only what runs now, so it misses a session that is about to
start a build. If the owner says that other sessions work on the same host, treat it as shared.

On a shared host, run the floor and let CI verify. On an idle host with one agent, run the
project's local check suite before the first push.

A team lead sets the mode once for each wave, not for each slice, from the largest number of
implementers that the wave runs at once, slices that unlock later included. Every implementer sees
an idle host when it starts, and then they all start their suites together. When one implementer
runs heavy tiers on an idle host, the lead runs none until it finishes. On a shared host, only the
lead runs a heavy tier, and only in one worktree at a time.

A reviewer builds nothing. It reads the diff with git, and takes build and test results from the
local evidence in its brief and from the PR's checks. It judges the checks that have finished,
reports the rest as pending, and leaves the final CI result to the gate.
