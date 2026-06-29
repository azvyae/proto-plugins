# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo stores non-WASM plugin TOML files for [Proto](https://moonrepo.dev/proto), the multi-language version manager from moonrepo. Proto uses these files to discover, download, and install CLI binaries. The actual binaries are hosted by their original creators — this repo only contains the plugin metadata.

## Conventions

- Each plugin lives as a single TOML file under `plugins/`.
- The filename (without extension) is the plugin **id** used by Proto (e.g. `biome.toml` → `proto install biome`).
- Use kebab-case for filenames.
- No build, lint, or test tooling — this is a metadata-only repo.

## Adding a new plugin

When asked to add a new plugin, follow this workflow:

1. **Research the tool**: Find the official release URL pattern (GitHub releases, etc.), supported platforms, arch naming conventions, and whether binaries are standalone or archived.
2. **Create `plugins/<tool-name>.toml`** using the schema below.
3. **Validate** by checking the TOML parses and all token references (`{version}`, `{download_file}`, `{arch}`, `{libc}`) are consistent.
4. **Commit** with message: `Added <tool-name> plugin`.

### TOML schema

```toml
name = "Tool Name"
type = "cli"

[resolve]
git-url = "https://github.com/<owner>/<repo>/"
version-pattern = "^(?:prefix)?v?(?<major>[0-9]+)\\.(?<minor>[0-9]+)\\.(?<patch>[0-9]+)"

[platform.linux]
download-file = "<tool>-linux-{arch}{libc}"

[platform.macos]
download-file = "<tool>-darwin-{arch}"

[platform.windows]
download-file = "<tool>-win32-{arch}.exe"

[install]
download-url = "https://github.com/<owner>/<repo>/releases/download/<tag-pattern>/{download_file}"
unpack = false

[install.arch]
aarch64 = "arm64"
x86_64 = "x64"

[install.libc]
gnu = ""
musl = "-musl"
```

### Key rules

- `name` and `type` are required. `type` must be one of: `cli`, `language`, `dependency-manager`, `package-manager`.
- `[resolve].git-url` and `[resolve].version-pattern` tell Proto how to discover available versions.
- `[platform.<os>].download-file` defines the binary filename per OS. Use `{arch}` and `{libc}` tokens.
- `[install].download-url` is the download URL template. Supports `{version}`, `{download_file}`, `{arch}`, `{libc}` tokens.
- `[install.arch]` maps Rust arch names to the naming convention used in download filenames (e.g. Rust's `aarch64` → download's `arm64`).
- `[install.libc]` maps libc variants (e.g. `musl` → `-musl` suffix).
- Set `unpack = true` only if the download is an archive (tar.gz, zip, etc.). Most single-binary CLIs use `unpack = false`.
- If the tool doesn't publish checksums, omit `[install].checksum-url`.

### Publishing to Proto's registry

After committing the TOML file, the plugin is still not discoverable by Proto users. To publish:

1. Open a PR against [moonrepo/proto](https://github.com/moonrepo/proto) editing `registry/data/third-party.json`.
2. Add an entry: `{"id": "<tool-name>"}` to the `plugins` array.
3. Run `just gen` to validate.

This repo and the proto registry PR are separate steps — commit the TOML here first, then handle registry publishing separately.

## Reference

- See `plugins/biome.toml` for a complete working example.
- Full schema reference: https://moonrepo.dev/docs/proto/non-wasm-plugin
