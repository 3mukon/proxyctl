---
id: DOC-mod-host
type: doc
title: macOS runtime layer
status: current
visibility: public
date: 2026-11-17
summary: Run the local engine, call its control API, and manage the system service.
scope: ["Sources/Host/**"]
tags: []
---

## Responsibilities

Run the bundled engine and select the first healthy member of each group independently. Manage the system TUN, independent PF protection, timed trials, and offline recovery. Loopback preview and node probes are diagnostic processes. [System operation and recovery](../../docs/operations.md#system-operation-and-recovery)

## Not responsible for

Profiles and its callers choose routing policy and node priority. The CLI renders the interface.

## Interface

`Engine` queries, tests, and selects nodes. `ProtectedService` manages the TUN and watchdog jobs. It verifies a routing update after restarting the engine under PF. `RoutingRollback` keeps the previous configuration available until verification commits, allowing the watchdog to restore it after an interruption. `TunnelCheck` checks routes, reachability, and whether a loopback upstream belongs to another packet tunnel. `PacketFilter` owns its anchor and enable reference.

`Host.swift` provides file utilities. `Command.swift` runs child processes and keeps interactive administrator commands attached to the foreground terminal. Authenticated management commands use the current CLI with the installed system profile and wait for its lock for up to 15 seconds. The watchdog uses the root-owned driver and retries a busy lock on its next scheduled check.

## Dependencies

Host uses macOS system tools, bundled sing-box, and the read-only interface of `Profiles.ManagedProfile`.
