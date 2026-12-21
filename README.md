# publisher-nuget

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-nuget?label=version&color=blue)](https://github.com/SemRels/publisher-nuget/releases/latest)
[![CI](https://github.com/SemRels/publisher-nuget/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-nuget/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-nuget)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-nuget/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-nuget)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-nuget)](https://api.reuse.software/info/github.com/SemRels/publisher-nuget)

Publishes an existing `.nupkg` using the NuGet v3 service index and package push
protocol. The API key is sent only in the `X-NuGet-ApiKey` header of the upload
request, not in command-line arguments. HTTPS is required and redirects are not
followed.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-nuget`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/publisher-nuget
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-nuget/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/publisher-nuget:latest
```

The plugin speaks the NuGet HTTP protocol itself and does not call `dotnet`, so
the image is usable as is. The `.nupkg` file must be available inside the
container, for example through a volume mount.

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/publisher-nuget:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/publisher-nuget/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-nuget"
    phase: release
    args:
      file: dist/example.nupkg
      source: https://api.nuget.org/v3/index.json
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Required | Path to the `.nupkg` to publish. | |
| `source` | `SEMREL_PLUGIN_SOURCE` | Optional | NuGet v3 service index URL; must be HTTPS. Only configure a trusted index, since its publish resource receives the API key. | `https://api.nuget.org/v3/index.json` |
| | `NUGET_API_KEY` | Required unless dry run | API key for the push request. Read from the environment only. | |

## Behavior

The package must contain exactly one root `.nuspec` with a version exactly
matching the release version. Sources requiring authentication to read the
service index or protocols other than NuGet v3 are not supported. Symbol
packages are not published separately. With `SEMREL_DRY_RUN=true` the plugin
validates the archive without an API key or network access; it does not check
remote availability or credentials.

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version; a leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Fallback for `SEMREL_VERSION` when that is empty. |
| `SEMREL_DRY_RUN` | Boolean (`true`/`false`); when true the command is previewed instead of executed. |

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-nuget/
