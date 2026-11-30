# Proxyctl

A system proxy and firewall for macOS. Proxyctl sends public traffic through the bundled sing-box engine. Routing can use direct forwarding, an ordered proxy group, a specific node, or an external proxy. Independent PF protection blocks bypass. The release requires Apple Silicon and macOS 26 or later.

## Getting started

1. Download `proxyctl-<version>-macos-arm64.tar.gz` from [GitHub Releases](https://github.com/3mukon/proxyctl/releases). Extract it and run `sh install.sh` from the extracted folder using your regular account.
2. Run `proxyctl`. Type `/` for commands and `/help` for shortcuts. Use `/lang` to choose Simplified Chinese or English. See [console controls](docs/operations.md#console-controls).
3. Add a share link with `/nodes add` or a sing-box client file with `/nodes import`. Run `/check` to check forwarding. [Importing nodes](docs/operations.md#import-nodes)
4. Run [`/system start`](docs/operations.md#start-the-system-proxy) and complete the macOS authentication prompt. Use `/status` to see the tunnel, firewall, and startup-at-boot state.

The [operations guide](docs/operations.md) covers routing, daily use, diagnostics, and offline recovery. Run `proxyctl help` for the shell command catalog.

## Development

`sh scripts/build.sh` builds into `.build/release/` and requires Apple Command Line Tools. It verifies the pinned engine archive before packaging. For an offline build, pass the official archive as an argument.

`sh scripts/check.sh` builds the release and runs isolated end-to-end tests on the Mac. See the [documentation index](docs/INDEX.md).

## License

Proxyctl's code and documentation are under the [MIT License](LICENSE). See [distribution](docs/distribution.md) for the bundled engine's license, corresponding source, and packaging instructions.
