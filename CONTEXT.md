# cmux Product Context

This context defines product language for cmux platform support discussions.

## Language

**Linux desktop app**:
A first-class cmux GUI application that runs locally on Linux for daily interactive use.
_Avoid_: Linux compatibility, Linux relay, headless Linux

**Linux relay CLI**:
The VM- or SSH-side cmux command that relays automation requests back to a local cmux app.
_Avoid_: Linux app, Linux desktop app

**Linux shell**:
A separate Linux-specific GUI host for cmux desktop behavior that reuses portable internals where practical.
_Avoid_: Shared app rewrite, Swift-on-Linux port

**Terminal-first MVP**:
The first Linux desktop milestone focused on local terminal workspaces, tabs, splits, notifications, configuration, packaging, and socket/CLI automation.
_Avoid_: Full parity MVP, browser-first MVP

**cmux automation contract**:
The user-facing CLI and socket behavior that scripts use to control cmux workspaces, surfaces, panes, input, and notifications.
_Avoid_: Linux-specific API, new automation API

**cmux config compatibility**:
The Linux desktop app honoring the existing cmux configuration model before broader terminal-renderer configuration parity.
_Avoid_: Linux-specific config, full Ghostty config parity for MVP

**Linux notification parity**:
The Linux desktop app preserving cmux in-app attention indicators and emitting system desktop notifications when available.
_Avoid_: Desktop-only notifications, no notification MVP

**Arch-first Linux support**:
The initial Linux desktop acceptance target optimized for Arch-based developer machines before broader distro packaging.
_Avoid_: Ubuntu-first support, multi-distro MVP

**Wayland-first Linux support**:
The initial Linux desktop acceptance target optimized for Wayland sessions before X11 parity is required.
_Avoid_: X11-first support, display-server agnostic MVP

**Linux shortcut mapping**:
The Linux default keyboard shortcut scheme that maps macOS Command-based cmux actions to configurable Ctrl-based equivalents.
_Avoid_: Super-primary mapping, shortcut drift

**Local shell parity**:
The Linux MVP matching cmux local terminal session behavior for PTYs, working directories, environments, process lifecycle, OSC notifications, and socket-driven input.
_Avoid_: Full session parity, basic PTY only

**Local-only Linux MVP**:
The Linux desktop milestone that excludes signed-in account, team, billing, and Cloud VM workflows.
_Avoid_: Full auth and VMs, Cloud VM attach MVP

**AUR-first packaging**:
The initial Linux install path delivered through Arch User Repository packaging before broader binary distribution.
_Avoid_: Source-only MVP, AppImage-first packaging

**Canonical cmux naming**:
The Linux desktop app and CLI using the same `cmux` product and command name as the rest of the project.
_Avoid_: cmux-linux, cmux-preview

**Contract-first reimplementation**:
The Linux implementation approach that preserves cmux behavior contracts while reimplementing platform runtime code where direct reuse is impractical.
_Avoid_: Swift package port, shared Rust core, duplicate freely

**Agent workflow proof**:
The Linux MVP acceptance scenario where a user installs cmux, runs multiple local agent terminals, uses tabs/splits, receives attention notifications, and automates the app through the cmux CLI/socket contract.
_Avoid_: Generic terminal proof, packaging-only proof

**cmux visual identity**:
The recognizable cmux layout and interaction language of sidebars, tabs, splits, and attention indicators adapted to the host platform.
_Avoid_: Exact macOS clone, generic Linux terminal UI

## Relationships

- A **Linux desktop app** is distinct from the existing **Linux relay CLI**.
- The **Linux relay CLI** can support workflows that involve Linux without making cmux a **Linux desktop app**.
- The **Linux desktop app** will be delivered through a **Linux shell**, while the macOS Swift/AppKit app remains intact.
- The **Terminal-first MVP** proves the **Linux shell** before browser-pane parity is required.
- The **Linux shell** should preserve the **cmux automation contract** instead of creating a Linux-specific automation surface.
- The **Terminal-first MVP** prioritizes **cmux config compatibility** over full Ghostty configuration parity.
- The **Terminal-first MVP** includes **Linux notification parity** for both in-app and system-level attention signals.
- The **Linux desktop app** starts with **Arch-first Linux support** before expanding to other distributions.
- **Arch-first Linux support** is **Wayland-first Linux support** for MVP validation.
- The **Linux desktop app** uses **Linux shortcut mapping** instead of treating macOS shortcuts as literal Linux defaults.
- The **Terminal-first MVP** targets **Local shell parity** before SSH, Cloud VM attach, reconnect, and full session restoration parity.
- The **Terminal-first MVP** is a **Local-only Linux MVP**.
- **Arch-first Linux support** uses **AUR-first packaging** as the first installable distribution path.
- The **Linux desktop app** uses **Canonical cmux naming** even while MVP parity is incomplete.
- The **Linux shell** follows **Contract-first reimplementation** instead of directly porting the macOS Swift/AppKit runtime.
- The **Terminal-first MVP** is accepted through an **Agent workflow proof**.
- The **Linux shell** should preserve **cmux visual identity** without cloning macOS-specific chrome.

## Example Dialogue

> **Dev:** "When we say Linux compatibility, are we improving the VM relay?"
> **Domain expert:** "No — here, Linux compatibility means a **Linux desktop app** users can run locally."
>
> **Dev:** "Should we rewrite the macOS app into a shared cross-platform app?"
> **Domain expert:** "No — build a **Linux shell** and reuse portable internals where it is practical."
>
> **Dev:** "Does the first Linux release need embedded browser panes?"
> **Domain expert:** "No — start with a **Terminal-first MVP** and add browser parity later."
>
> **Dev:** "Can Linux use a different automation API if it is easier?"
> **Domain expert:** "No — preserve the **cmux automation contract** so scripts and docs stay portable."
>
> **Dev:** "Should Linux match every Ghostty setting in the first milestone?"
> **Domain expert:** "No — prioritize **cmux config compatibility** and map only the terminal appearance settings needed for the MVP."
>
> **Dev:** "Can notifications wait until after the terminal UI works?"
> **Domain expert:** "No — the **Terminal-first MVP** needs **Linux notification parity** because agent attention is core to cmux."
>
> **Dev:** "Should we validate Ubuntu packages first because they are common?"
> **Domain expert:** "No — start with **Arch-first Linux support** for the initial developer target."
>
> **Dev:** "Should X11 parity block the first Linux milestone?"
> **Domain expert:** "No — make it **Wayland-first Linux support** and handle X11 after the primary path works."
>
> **Dev:** "Should Command shortcuts become Super shortcuts on Linux?"
> **Domain expert:** "No — use **Linux shortcut mapping** with Ctrl-based defaults and keep them configurable."
>
> **Dev:** "Does the first Linux terminal need every SSH and Cloud VM edge case?"
> **Domain expert:** "No — the first milestone needs **Local shell parity**."
>
> **Dev:** "Should account sign-in or Cloud VMs be in the first Linux release?"
> **Domain expert:** "No — keep it a **Local-only Linux MVP**."
>
> **Dev:** "Is a source build enough for the Arch-first release?"
> **Domain expert:** "No — use **AUR-first packaging** so users have an install path."
>
> **Dev:** "Should the Linux binary be called cmux-linux until it reaches parity?"
> **Domain expert:** "No — use **Canonical cmux naming** so automation and docs stay aligned."
>
> **Dev:** "Should Linux share the macOS Swift packages wherever possible?"
> **Domain expert:** "Not by default — use **Contract-first reimplementation** and only reuse code when it naturally fits."
>
> **Dev:** "How do we know the Linux MVP is useful enough?"
> **Domain expert:** "It passes the **Agent workflow proof**, not just a generic terminal smoke test."
>
> **Dev:** "Should the Linux UI look like a native Linux terminal instead of cmux?"
> **Domain expert:** "No — preserve **cmux visual identity** while adapting platform chrome."

## Flagged Ambiguities

- "Linux compatibility" was used ambiguously because the repo already contains Linux relay functionality; resolved: for this initiative it means **Linux desktop app**.
