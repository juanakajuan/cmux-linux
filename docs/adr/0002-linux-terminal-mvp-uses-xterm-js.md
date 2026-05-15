# Linux Terminal MVP Uses xterm.js

The Linux terminal-first MVP will use xterm.js for terminal rendering inside the Tauri/WebView shell instead of requiring libghostty embedding from day one. This lets the Linux effort prove cmux workspaces, tabs, splits, notifications, configuration, packaging, and socket/CLI automation sooner, while accepting reduced Ghostty rendering/configuration fidelity in the first milestone.

## Considered Options

- xterm.js MVP: selected for fastest integration with the chosen Tauri/WebView shell.
- libghostty from day one: rejected for the MVP because the current cmux integration is AppKit/Metal-heavy and Linux embedding needs separate proof.
- Prototype both before deciding: rejected for now because the product milestone favors early vertical delivery over renderer certainty.
- No Ghostty requirement: rejected because Ghostty compatibility remains part of cmux's product identity even if the Linux MVP initially falls short.
