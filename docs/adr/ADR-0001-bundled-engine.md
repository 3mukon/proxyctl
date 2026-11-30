---
id: ADR-0001
type: adr
title: Bundle a separate engine with the CLI
status: accepted
visibility: public
date: 2026-11-17
summary: Keep interaction, privileges, and traffic handling in separate processes.
scope: ["Sources/**", "scripts/**"]
tags: []
supersedes: []
superseded_by: []
---

## Context

Users need a macOS console that works after installation and a proxy that can keep running after the terminal closes. An existing client may own routing, system DNS, and independent protection. Each needs verification before the new service takes over.

## Options

- Use the system `sing-box` command. This requires a separate installation and creates version differences.
- Edit JSON and restart on each node change. This interrupts connections and makes outages harder to distinguish from routine switches.
- Launch the engine from a GUI client. This ties the service to another app and a login session.
- Bundle a pinned executable and manage it with separate system jobs. This gives the CLI a known engine version and the system service its own lifecycle.

## Decision

Ship a native Swift CLI with a separate, pinned sing-box executable. Run the console as the current user and invoke authenticated commands for system management. System jobs manage the engine and watchdog through launchd. The watchdog owns PF separately from the traffic engine and can restore a verified deployment after a restart.

Use a foreground loopback preview for forwarding checks before taking over the system route. System startup performs a timed TUN trial and a separate PF trial before it verifies the deployment. The loopback control API and selectors let each group change its member without restarting the engine. The product owns the service lifecycle and offline rollback. [System trial](../operations.md#manual-system-trial) · [sing-box selector](https://sing-box.sagernet.org/configuration/outbound/selector/) · [sing-box Clash API](https://sing-box.sagernet.org/configuration/experimental/clash-api/)

## Consequences

The package can be installed offline. System jobs can run after the console closes, and PF can stay active during an engine failure. Proxyctl validates the TUN data path and PF enforcement separately. A release maintains the bundled engine's notices and links the corresponding source and build inputs. [Distribution](../distribution.md)
