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
`semrel-plugin-publisher-nuget`. semrel starts it as a gRPC plugin and calls
its `PublisherPlugin.Publish` RPC (see [Protocol](#protocol)). Install the
binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
env/stdout/exit-code protocol is no longer supported: running the binary
directly only answers `--version` and `--info`; otherwise it prints a hint and
exits with code 2.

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
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table (for example in your CI environment)
instead of using `args`; an entry in `args` takes precedence.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Required | Path to the `.nupkg` to publish. | |
| `source` | `SEMREL_PLUGIN_SOURCE` | Optional | NuGet v3 service index URL; must be HTTPS. Only configure a trusted index, since its publish resource receives the API key. | `https://api.nuget.org/v3/index.json` |
| | `NUGET_API_KEY` | Required unless dry run | API key for the push request. Read from the environment only. | |

## Behavior

The package must contain exactly one root `.nuspec` with a version exactly
matching the release version. Sources requiring authentication to read the
service index or protocols other than NuGet v3 are not supported. Symbol
packages are not published separately. In a dry run (`semrel release
--dry-run`) the plugin validates the archive without an API key or network
access; it does not check remote availability or credentials. After a
publication the `Publish` response lists the package as `<id>@<version>`.

## Release context used

The plugin reads these fields of the gRPC release context:

| Field | Description |
| --- | --- |
| `version` | Release version; a leading `v` is removed. |
| `next_version` | Fallback for `version` when that is empty. |
| `dry_run` | When true the package is validated and previewed instead of published. |

## Testing

Call the plugin through semrel instead of running the binary directly:

```sh
semrel plugin call ./bin/plugin --phase release --version 1.2.3 --arg file=MyPackage.1.2.3.nupkg --dry-run
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-nuget/
