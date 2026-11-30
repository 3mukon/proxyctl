---
id: DOC-glossary
type: doc
title: Proxyctl glossary
status: current
visibility: public
date: 2026-11-17
summary: Shared technical terms
scope: []
tags: []
---

| Term | Meaning |
| --- | --- |
| Node | A named proxy outbound that connects to a specific server. |
| Selector | A sing-box outbound that uses a selected member for new traffic. |
| Proxy group | An ordered set of nodes that uses its first healthy member. |
| Default proxy group | The group used by rules and presets that select the default proxy outbound. |
| Preset | An editable collection of routing matches assigned to one outbound. |
| Catch-all | The outbound used when no preset or custom rule matches, shown as **Everything else**. |
| External proxy | A configured HTTP CONNECT or SOCKS5 endpoint that sing-box can use as an outbound. |
| Preview | A diagnostic loopback proxy that runs in the foreground of a terminal. |
| TUN | The virtual interface that sends system traffic to sing-box. |
| PF | The macOS packet filter that blocks ordinary public egress outside the managed TUN. |
| Protected system mode | The system TUN with independent PF protection and a watchdog. |
