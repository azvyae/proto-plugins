# proto-plugins

Public repository for non-WASM plugin definitions used by [Proto](https://moonrepo.dev/proto), the multi-language version manager from moonrepo.

Each TOML file in this repo describes how Proto discovers, downloads, and installs a CLI tool's binary. The actual binaries are hosted by their original creators (e.g. GitHub releases); this repo only holds the plugin *metadata* that tells Proto where to find them.

## Structure

```
plugins/
  biome.toml
  <tool-name>.toml
```

- Each plugin is a single TOML file under `plugins/`.
- The filename (without extension) is the plugin **id** — this is what users reference in `.prototools` (e.g. `proto install biome`).

## Adding a new plugin

### 1. Create the TOML file

Create `plugins/<tool-name>.toml` following the schema below. See the [Proto non-WASM plugin docs](https://moonrepo.dev/docs/proto/non-wasm-plugin) for the full reference.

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

### Key fields

| Field | Required | Purpose |
|---|---|---|
| `name` | yes | Human-readable tool name |
| `type` | yes | One of: `cli`, `language`, `dependency-manager`, `package-manager` |
| `[resolve].git-url` | yes | Git repo to scan for version tags |
| `[resolve].version-pattern` | yes | Regex to extract semver from tag names |
| `[platform.<os>].download-file` | yes | Filename template per OS; use `{arch}`, `{libc}` tokens |
| `[install].download-url` | yes | URL template for the binary; supports `{version}`, `{download_file}`, `{arch}`, `{libc}` tokens |
| `[install].unpack` | no | Set to `true` if the download is an archive (tar, zip, etc.) |
| `[install].checksum-url` | no | URL for checksum verification |
| `[install.arch]` | no | Maps Rust arch names to download-filename arch names (e.g. `aarch64` → `arm64`) |
| `[install.libc]` | no | Maps libc variants (e.g. `musl` → `-musl` suffix) |

### 2. Publish to Proto's registry

To make the plugin discoverable via `proto search` and `proto install`, add an entry to the [proto registry](https://github.com/moonrepo/proto/tree/master/registry):

1. Fork [moonrepo/proto](https://github.com/moonrepo/proto).
2. Edit `registry/data/third-party.json` — add an entry with at minimum:
   ```json
   {
     "id": "<tool-name>"
   }
   ```
3. Run `just gen` (or `cargo run -p proto_codegen`) to validate and format.
4. Open a PR against moonrepo/proto. Once merged, the plugin appears in search results.

### 3. Commit to this repo

Commit the TOML file with a conventional message:

```
Added <tool-name> plugin
```

## Examples

See `plugins/biome.toml` for a complete working example of a non-WASM plugin for a single-binary CLI tool.

## Links

- [Proto documentation](https://moonrepo.dev/proto)
- [Non-WASM plugin reference](https://moonrepo.dev/docs/proto/non-wasm-plugin)
- [WASM plugin reference](https://moonrepo.dev/docs/proto/wasm-plugin)
- [Proto registry (publishing)](https://github.com/moonrepo/proto/tree/master/registry)
