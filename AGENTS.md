---
created_on: 2026-10-14 10:04
last_modified: 2026-12-03 15:58
status: current
---

# agent-wrap

Interactive agent terminal with a three-row project header. Parent instructions in `../AGENTS.md` apply.

## Commands

- Build the local artifact: `just build` (`bin/agent-wrap`).
- Prepare dependencies and the native terminal library: `just setup`.
- Run: `just run -- pi`; compact diagnostics: `just run-ai -- pi`.
- Tests: `just test`; strict format/lint: `just lint`; coverage: `just coverage`.
- Documentation: `just doc`; complete checks: `just check`.
- Format only this package: `cargo fmt --package agent-wrap`.

## Native setup

- External libraries resolve from public, pinned GitHub revisions in `Cargo.toml`. The terminal dependency builds its checksum-pinned Ghostty source using its own `scripts/native.sh` and retains its native cache with the Cargo checkout. Consult [tui-frame prerequisites](https://github.com/alexgorbatchev/tui-frame-rust/blob/main/AGENTS.md) for Zig, libclang, SDK, and build prerequisites.
- Explicit build and lint commands use supervised scratch under `.tmp/`. Bash and core Perl handle foreground terminal ownership and process-group cleanup. Tests inherit the system temporary directory.
- Git on PATH is required for metadata resolution and real subprocess tests. Tests use isolated fixtures and real PTYs. They can run without installed agents or user transcripts.
- Preserve upstream licenses and record local native dependency patches in `DEPENDENCIES.md`. Literal log paths use the vendored log4rs native path APIs; never reintroduce environment expansion or lossy path conversion.

## Runtime contracts

- Use Clap for all argument and value parsing. Keep executable and child arguments as native `OsString` values and pass them directly to the PTY command without shell interpretation.
- Keep the header exactly three rows. Use terminal cell widths, preserve the original color block on narrow screens, and rewind the visited-project trail when returning to an earlier project.
- Resolve task directories from typed parsed events and existing paths. Never execute shell text reported by an agent. Preserve the last valid context when a Git/path lookup fails, including the last successfully resolved per-session base.
- Observe only processes in the launched child's native session. Declare alias candidates from captured metadata without changing process names, command lines, or creation times. Keep candidate PID reuse validation in the shared watcher.
- Use a frame controller in observation callbacks. Cancel and join observation workers before dropping logging or temporary state; keep the console borrowed and let its native owner restore terminal modes.
- Keep wrapper tracing out of terminal stdout/stderr. Install the shared logging dispatch on all worker and blocking threads; return logging/cleanup failures through the one top-level error printer.
- Hold advisory ownership locks for the lifetime of temporary state and session-shaped logs. Never prune live owners, follow lock symlinks, or apply cross-session log pruning to an explicit log destination. Keep every watcher checkpoint in the owned session cache.

## Documentation and verification

- `skills/agent-wrap/SKILL.md` is the canonical operational guide and is embedded verbatim by `agent-wrap skill`, preserving this project's source contract. `agent-wrap skill install <dir>` uses Git at invocation time to install the guide and companions into `<dir>/agent-wrap`. Update the guide in the same change as any command, argument, flag, default, environment, output, exit, or side-effect change; update `last_modified` and keep the live command-tree drift test passing.
- For executable behavior changes, add or update meaningful behavioral tests and apply the coverage scope and metrics in the `programming` skill. `just coverage` measures first-party Rust source and excludes scripts and vendored dependencies. Use real processes, PTYs and filesystem fixtures for lifecycle and ownership behavior. Temporarily disable the implementation, verify the behavioral test fails, restore it, and rerun checks.
- Use `termctrl` to drive interactive smoke checks. Capture the visible terminal window with `agent-snip` at matching terminal dimensions, compare the before and after PNGs with `agent-snip image diff`, and retain accepted screenshots under `.state/ui-evidence/`. Verify native macOS runtime behavior by running on macOS.
- Keep standing rules here; keep progress and test-run history in `.tmp/` or conversation. Never publish releases, tags, packages, or production deployments without explicit authorization.
- Keep CI disabled until explicitly authorized to enable it. Run `just check` locally and require independent review before integrating ticket changes.
