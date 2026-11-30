---
id: DOC-operations
type: doc
title: Proxyctl operations
status: current
visibility: public
date: 2026-11-17
summary: Configure nodes and presets, verify forwarding, and manage protection and recovery.
scope: ["Sources/**", "scripts/install.sh"]
tags: []
---

The system TUN captures public traffic for sing-box. The routing policy selects direct forwarding, a proxy group, an individual node, or an external proxy. Independent PF protection blocks ordinary public egress around the tunnel.

## Console controls

Type `/` to open the command list. The top-level list matches the beginning of a command name. After a command and a space, suggestions match its subcommands or the current argument. Use Up and Down to select a suggestion. Enter or Tab inserts it with a space and shows the next choices. With no highlighted row, Enter runs a complete command. If an argument is required, Enter restores the previous highlight in that list.

Esc backs out one step at a time. It clears a selection, hides suggestions, or backs up through the draft and the current page. In guided forms it also clears active input before returning to the previous step. Tab reopens suggestions. With an empty input, use Left and Right to page through results. With suggestions closed, Up and Down browse recent commands.

Use `/help` for commands and shortcuts, `/lang zh` or `/lang en` to save the interface language, and `/quit` to exit.

## Routing configuration

### Import nodes

Open `/nodes add` and paste one share link per line into the masked field. Press Enter to confirm. Enter on a blank field reads the clipboard. The shell equivalent accepts piped links with `proxyctl nodes add --stdin`. Additional links append to the existing candidate order and preserve the routing policy.

Use `/nodes import` or `proxyctl nodes import FILE` for sing-box client JSON with an `outbounds` array. Select nodes by number or repeat `--node NODE` in priority order. Use `--group NAME` to import the order of a source selector or URL-test group that contains native nodes. Use `/nodes` to view the resulting inventory, protocols, entry address types, and priority.

Supported share-link schemes include Shadowsocks, VMess, VLESS, Trojan, Hysteria, Hysteria2, TUIC, AnyTLS, SOCKS, HTTP CONNECT, SSH, Snell, and Naive. Transport and authentication options depend on the pinned engine. Use native sing-box JSON for options the link importer cannot represent. [SIP002 share links](https://shadowsocks.org/doc/sip002.html) · [Xray share links](https://github.com/XTLS/Xray-core/discussions/716) · [Hysteria2 URI scheme](https://v2.hysteria.network/docs/developers/URI-Scheme/)

The bundled engine validates a generated profile before it is saved. Proxyctl reads the clipboard locally. Private configuration under `~/Library/Application Support/Proxyctl` uses mode 700 for the directory and mode 600 for configuration files.

### Proxy groups

Open `/groups edit` to select an existing group or create a named group. In the editor, add an imported node or select a member to move it up, move it down, or remove it. Choose **Save changes** to keep the new order. In the shell, use `proxyctl groups set NAME NODE...` for a named group or `proxyctl groups default NODE...` for the default group. Change all rules and presets that refer to a named group before removing it, including disabled presets.

Each group uses its first healthy member in priority order. During failover or failback, healthy established connections keep their paths. If all members fail, new connections bound to that group fail. A rule bound to an individual node keeps that outbound when the node becomes unavailable. Use `/groups` to see group priorities and the selected members of running groups. Group health checks and node probes use Google's `generate_204` endpoint by default.

### Presets

New profiles enable Claude, GPT, and Gemini and assign them to the default proxy group. Use `/presets route` to assign a built-in preset to any configured group or individual node. Custom collections can also use direct forwarding or the configured external proxy. Complete `edit` in `/presets edit` to select an existing collection or **New preset**. Run the completed command to edit members and the outbound, or delete a custom collection. The `/presets` completion menu also offers enable and disable actions. [Claude Code network configuration](https://code.claude.com/docs/en/network-config) · [OpenAI network recommendations](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)

Supplied preset names follow the interface language. Select one by its Chinese label, English label, or stable command identifier. Custom presets display the name you give them.

Gemini covers dedicated production hosts for the web and macOS apps, Google AI Studio, the Gemini Developer API, the default Gemini CLI and Code Assist services, and the Antigravity apps, orchestration APIs, and updaters. Shared Google Account, Workspace, media, and Vertex AI hosts follow the rest of the routing policy. A saved Gemini preset keeps its members and outbound when the built-in list changes. [Gemini app hosts](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/gemini-app-firewall-settings) · [Gemini API](https://aistudio.google.com/api-reference) · [Gemini Code Assist endpoints](https://docs.cloud.google.com/gemini/docs/codeassist/set-up-gemini#configure_the_firewall_for_api_traffic_between_your_ide_and_google) · [Antigravity endpoints](https://docs.cloud.google.com/docs/security/compliance/deploy-antigravity-us-public-sector) · [Antigravity enterprise endpoints](https://antigravity.google/docs/enterprise#network-allowlists-and-mtls-endpoints)

### Custom rules and catch-all

Use `/rules` to see custom rules and **Everything else**, the catch-all used when no earlier rule matches. It starts at DIRECT. Use `/rules default` to choose direct forwarding, a group, a node, or an external proxy for unmatched traffic.

Enabled presets run first in the displayed order, with the built-ins ahead of custom collections. To route a domain in a preset through a different group, move it into a separate preset. Custom rules check domain suffixes before IP ranges. Within each kind, the order is individual nodes in inventory order, named groups in creation order, the default group, the external proxy, and direct forwarding. [sing-box routing](https://sing-box.sagernet.org/configuration/route/) · [sing-box local rule sets](https://sing-box.sagernet.org/configuration/rule-set/)

Use `/rules add` to open guided entry or type a domain or IP/CIDR into the command. Both paths offer the same outbound choices. Completing `remove` in `/rules remove` lists the rules and their outbounds. When system rules are active, press Enter to read them and authenticate if prompted. Select a rule and press Enter once the complete command appears in the input.

```text
/rules add example.net proxy
/rules add work.example.net "group:Work"
/rules add files.example.net "node:US IPv6"
/rules add 203.0.113.0/24 direct
/rules remove example.net proxy
/presets route gpt "node:US IPv6"
/rules default "node:US IPv6"
```

### DNS

DIRECT uses an independent TLS resolver for destination lookups and for bootstrapping node hostnames. Proxied domains use synthetic A and AAAA addresses. Their other DNS queries use the selected outbound, including an individual node when the rule is bound to one. DIRECT connections can continue through a proxy node failure while the engine and direct path are healthy.

### External proxy

Use `/rules upstream` to view or change the endpoint. The console prompts for the address when you first select the external proxy. In the shell, use `proxyctl rules upstream socks5://HOST:PORT` or supply an HTTP or HTTPS CONNECT URL. Import an authenticated endpoint with `proxyctl nodes import FILE --upstream NODE`. A single rule, a custom preset, or the catch-all can use the endpoint. For all unmatched traffic, use `/rules default upstream`. Remove all references before clearing the endpoint with `proxyctl rules upstream off`. SOCKS5 can forward UDP when supported by the endpoint. HTTP CONNECT provides a TCP path. [SOCKS outbound](https://sing-box.sagernet.org/configuration/outbound/socks/) · [HTTP outbound](https://sing-box.sagernet.org/configuration/outbound/http/)

Stop any foreground Proxyctl preview before changing the endpoint. Apply an endpoint change to the system profile with [a new deployment](#apply-routing-changes). A failed upstream stays within the selected outbound policy.

A local external proxy needs an independent listening port with its own system tunnel disabled. Proxyctl rejects listeners owned by another VPN packet tunnel and probes the endpoint before takeover. Give the local proxy's remote server an explicit route through DIRECT or a selected group to avoid sending its traffic back to the catch-all. If the endpoint requires the other VPN's tunnel, import its node into Proxyctl and choose it as an outbound. Establish the complete path during the system trial.

When Proxyctl receives an already proxied connection, it sees the outer connection to that proxy's server. Forwarding that connection through DIRECT keeps the original proxy's exit at the destination. Routing can match the metadata visible to sing-box on its own inbound.

## System operation and recovery

### Start the system proxy

Configure the routing policy, then run `/system start` or `proxyctl start`. Proxyctl probes the local profile over the current network. If another VPN is active, pause it when prompted, then press Enter in the console or run the startup command again in the shell. Proxyctl checks the new network before taking over.

A first start or a changed profile verifies isolated node forwarding before requesting administrator authentication. It then saves the system profile, starts the offline watchdog, checks the TUN, and tests PF. Startup commits after both system checks pass. A failed or interrupted trial is covered by the offline rollback timer. A verified stopped deployment can start again with its saved protection when the local profile matches the saved revision.

A verified deployment without a recorded source revision can start with its existing settings. Once it is running, `/system apply` can synchronize saved routing changes. A new deployment replaces the full snapshot.

### Apply routing changes

While the protected engine is active, `/nodes` and `/groups` show the system profile. The console targets it for individual rule edits and route checks. Use `proxyctl system rules` to manage those rules from a script. Individual rules update the running rule sets for new connections. A profile update adds rule files for new groups and carries forward existing rules.

Saving a group, preset, or catch-all applies the policy after administrator authentication. PF stays loaded during the restart, so established connections may reconnect. A failed update restores the previous policy. The watchdog also recovers interrupted updates. The rules, presets, and groups views show whether local settings have reached the system. Use `/system apply` to retry a pending update. Changes to the node inventory or external proxy address require a new deployment. A group that uses a newly imported node depends on that node being present in the system profile.

### Lifecycle

| Console command | Shell command | Effect |
| --- | --- | --- |
| `/system start` | `proxyctl start` | Verify and start the system tunnel and PF |
| `/system apply` | `proxyctl system apply` | Retry applying saved routing changes |
| `/system stop` | `proxyctl stop` | Stop the tunnel and remove its PF rules and DNS entry for this boot |
| `/system enable` | `proxyctl enable` | Register a verified deployment to start at boot |
| `/system disable` | `proxyctl disable` | Remove the boot registration |
| `/system rollback` | `proxyctl system rollback` | Undo deployment, verification, and boot registration |

Use `/status` or `proxyctl system status` to inspect deployment, tunnel capture, PF, and startup at boot. A confirmed deployment has passed the timed trial. A verified stopped deployment can start again. Boot registration and current runtime are separate settings. The system LaunchDaemon can start before a user signs in. [Apple launchd jobs](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)

### Independent PF protection

PF drops ordinary public egress outside the product TUN. A dedicated effective group ID lets sing-box originate TCP and UDP for DIRECT and PROXY. Loopback, local-network services, and interface configuration have local exceptions. PF remains loaded if the engine exits.

For a verified deployment with autostart enabled, the watchdog waits for the macOS PF ruleset, then attaches its guard before checking the uplink or starting the TUN service. Protection begins when the guard loads. The watchdog retries transient startup failures while retaining active PF protection.

Firewall activation checks the live ruleset and refuses to override custom top-level rules or existing PF connection states. It uses its own anchor and enable reference. Rollback releases that reference, clears its rules, and restores the previous top-level filter when it still matches what Proxyctl installed.

### Offline recovery

`proxyctl system rollback` stops the managed tunnel, removes its DNS entry and PF rules, and clears verification and boot registration. An unconfirmed trial expires offline, including after the terminal closes. A failed PF trial removes its rules and leaves the TUN trial on a timer.

If the user command is unavailable, run the root-owned copy.

```sh
sudo '/Library/Application Support/Proxyctl System/proxyctl' system rollback
```

After rollback, the remaining system network configuration takes over. Manage third-party VPN clients from their own apps.

### Manual system trial

Use the individual trial commands when diagnosing a takeover.

1. Run `proxyctl system plan` for offline engine validation and PF syntax checks.
2. Run `proxyctl system prepare` on the current network. It probes each pinned node and finds a reachable member for the default group and each named group in use. Each probe has an eight-second connection limit and a twelve-second total limit, with one retry on failure. Authenticate to save the trial profile and engine.
3. Pause any competing system tunnel and run `proxyctl system trial`. The watchdog starts a four-minute offline rollback timer before starting the TUN. The trial checks both routing families, DIRECT HTTPS when configured, and the selected node. Enabled presets also verify transparent HTTPS using synthetic A and AAAA addresses.
4. Run `proxyctl firewall on` to check the tunnel and verify that PF blocks physical-interface bypass while TUN traffic works. The trial also checks IPv6 bypass when the uplink offers IPv6. This starts a fresh four-minute timer.
5. Run `proxyctl system keep` after checking the applications during the PF trial. This records verification and keeps the tunnel and PF active.

## Diagnostics

Use `/check` or `proxyctl check` to verify the running system path or probe the first configured node before startup. Complete `node` in `/check node` to open the node picker. After selecting a node, press Enter to run the completed command. The shell equivalents are `proxyctl check node NODE` and `proxyctl test NODE`.

Use `proxyctl doctor` to validate the local profile and check the engine version, `proxyctl logs` for recent engine logs, and `proxyctl firewall status` for PF status. `status --json`, `nodes --json`, and `groups --json` provide machine-readable output.

`proxyctl preview` starts a foreground loopback proxy for diagnostics. Point the test client at the listener. The default proxy port is 11082 and the control port is 19082. Use Ctrl-C to stop the preview.
