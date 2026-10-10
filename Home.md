Flavor is an open-source desktop app, daemon and CLI for using several Tailscale and Headscale networks at the same time on Linux, macOS and Windows. Start with the [project README](https://github.com/tame-gg/Flavor#readme) for an overview.

## Using Flavor

| Guide | What it covers |
| --- | --- |
| [Install, verify, upgrade and uninstall](Install) | Requirements, the release tarball, signature checks, Arch Linux packages, building from source, upgrading from Lattice, uninstalling |
| [macOS](macOS) | Installing on a Mac with Homebrew or the tarball, opening the unsigned build, the LaunchAgent, file locations, and what differs from Linux |
| [Windows](Windows) | Installing on Windows with the installer or the zip, the unsigned-installer warning, file locations, and what differs from Linux |
| [Getting started](Getting-Started) | Adding a Tailscale account or Headscale server, signing in, finding devices, connecting to a service |
| [Names, decisions and connections](Names-Decisions-and-Connections) | How Flavor tells overlapping addresses apart, Flavor names, the decision rules, Connection Inspector, Conflict Center, preferences, port forwarding, SOCKS5 and workspaces |
| [flavorctl reference](flavorctl-Reference) | Every command and option, with example output |
| [System-wide names (experimental)](System-Wide-Names) | The optional root helper: what it changes, how it is authorized and confined, and how to turn it on and off |
| [Troubleshooting](Troubleshooting) | Logs, diagnostics and fixes for common problems |

## How it works

| Page | What it covers |
| --- | --- |
| [Security model](Security-Model) | Privileges, local access control, credentials, logs, the webview, the helper and release integrity |
| [Architecture](Architecture) | Components, IPC, UI synchronization, data locations and repository layout |

## Project

- [Contributing](https://github.com/tame-gg/Flavor/blob/main/CONTRIBUTING.md): development setup, tests and pull requests
- [Security policy](https://github.com/tame-gg/Flavor/blob/main/SECURITY.md): how to report a vulnerability
- [Code of conduct](https://github.com/tame-gg/Flavor/blob/main/CODE_OF_CONDUCT.md)
