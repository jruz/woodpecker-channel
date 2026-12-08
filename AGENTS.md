# Agent instructions

`woodpecker-channel` is an MCP channel server that monitors Woodpecker CI pipelines and notifies Claude Code sessions on failure.

## Architecture

- `src/main.rs`: entrypoint, argument parsing, and command dispatch.
- `src/commands/`: one thin module per command.
- `src/core/`: business logic.
- `src/libs/`: self-contained units that could be extracted into their own crate.
- `src/utils/`: small generic helpers.
- `src/commands/version.rs`: version metadata from the release skill.
- `build.rs`: Git revision and build timestamp with typed errors using `thiserror`.
- `tests/main.rs`: integration test entrypoint.
- `tests/commands/`: tests that run the binary, one file per command.
- `tests/utils/`: shared test helpers.

## Layers

- `main.rs` calls `commands` and `utils`.
- `commands` calls `core` and `utils`.
- `core` calls `libs` and `utils`.
- `libs` calls `utils`.
- `utils` calls nothing.
- `just rust::architecture-check` enforces these rules with `scripts/architecture-check.nu`.

## Development

- Use `justfile` and `.just/` recipes for development tasks.
- Run Cargo commands through `sandbox`.
- `just check` must pass after changes.
- `just test` must pass after changes.
- `slop-detector` must pass after changes.

## Configuration tools

- `just tools::check` must pass after configuration changes.
- `just tools::fix` formats configuration.
- `.tools/` provides its own Nix shell through `.just/tools.just`.
- `just check` excludes configuration checks.
- Keep configuration checks outside CI.

## Release

- `just release bump patch|minor|major` starts a manual Woodpecker release from `main`.
- CI updates the version and publishes the release.
- `just release delete <tag>` deletes a published release and its tag.
