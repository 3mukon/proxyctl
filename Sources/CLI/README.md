---
id: DOC-mod-cli
type: doc
title: Terminal interface
status: current
visibility: public
date: 2026-11-17
summary: Provide the interactive console, diagnostics, and scripting interface.
scope: ["Sources/CLI/**"]
tags: []
---

## Responsibilities

Parse arguments, display local and system state, and dispatch commands. `Console.swift` owns the full-screen interface, including its overview, result pages, command completion, and guided forms. The shared content layout adapts to narrow terminals and preserves table headings across pages. The composer shows system capture and PF status. The terminal supplies the font family and size.

`Terminal.swift` and `terminal_support.c` handle input, terminal size, and restoration. Basic terminals use the libedit line console. See the [operations guide](../../docs/operations.md#console-controls) for keyboard behavior and daily commands.

The console adapts the Grok Build pager's bottom composer and contextual command list. Proxyctl uses fixed result pages with an explicit return shortcut. [Session layout](https://github.com/xai-org/grok-build/blob/2bdd1d6a6369de0e8c68132ea4539e9abd9e14a8/crates/codegen/xai-grok-pager/src/app/agent_view/render.rs) · [Prompt widget](https://github.com/xai-org/grok-build/blob/2bdd1d6a6369de0e8c68132ea4539e9abd9e14a8/crates/codegen/xai-grok-pager/src/views/prompt_widget/mod.rs)

## Not responsible for

Profiles owns node extraction and policy generation. Host owns network and process control.

## Interface

The executable opens the console with no arguments and accepts shell commands for scripts. Run `proxyctl help` for the shell catalog. Console forms for preset and group editing, node imports, rules, and the external proxy submit the same operations to the executable.

Protected commands request native terminal authentication in the full-screen buffer. The foreground child runs the command and the console restores terminal input and result rendering after it finishes.

## Dependencies

The CLI uses `Profiles`, `Host`, and macOS system libraries.

## Invariants

Full-screen and line consoles share the command catalog. In the full-screen console, completion fills the input and a separate Enter executes the completed command. The console reports deployment status independently of an isolated diagnostic listener.
