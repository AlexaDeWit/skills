# Host limits

How to verify a change locally without starving the host. `orchestrate-implementation`,
`implement-ticket`, and `design-agent-workflow` defer here. When the project defines its own host
limits (see the host-limits row in `adopt-orchestration`), the project wins on any conflict.

## Heavy tiers

A heavy tier takes minutes of CPU and gigabytes of memory, so two of them on one host at the same
time starve each other. Five concurrent `nix flake check` runs on one 8-core laptop took 1.5 to 3
hours each, and four of them did not finish. Treat each of these as heavy:

- A cold or full build of a workspace. Each worktree has its own build directory (`target/` for
  Cargo), so the first build in a new worktree is a cold build.
- A lint that compiles. `cargo clippy` builds the whole crate graph, so it is a build, not a lint.
- An instrumented build, such as coverage with `cargo llvm-cov`, which compiles every dependency
  again.
- `nix flake check`, which builds every check that the flake defines. In a Rust flake that is
  usually the formatter, clippy, the tests, and coverage, so one run is several full builds.
- A container-backed suite. Concurrent runs also leave orphaned containers.

## The no-build floor

The floor is what an agent runs on a shared host:

- a lint that does not compile, on the changed files
- a focused test of code that is already built, such as `cargo test -p <crate>` in a worktree whose
  `target/` is warm. A test that starts a first build is a heavy tier.
- the formatter, last

The PR's CI runs everything else.

## Choose the mode

The host is shared when two or more agents verify at the same time, in any worktree or session, or
when another heavy tier already runs. Before you start a heavy tier, look for one:

```sh
pgrep -lf 'rustc|clippy-driver|nix (flake check|build)'
docker ps
```

On a shared host, run the floor and let CI verify. On an idle host with one agent, run the
project's local check suite before the first push.

A team lead sets the mode once for each wave, not for each slice. Every implementer sees an idle
host when it starts, and then they all start their suites together.

While implementers work, only the team lead runs a heavy tier, and only in one worktree at a time.
A reviewer builds nothing: it reads the diff with git and takes the build and test results from
the PR's CI.
