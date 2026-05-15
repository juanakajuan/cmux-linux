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

## Relationships

- A **Linux desktop app** is distinct from the existing **Linux relay CLI**.
- The **Linux relay CLI** can support workflows that involve Linux without making cmux a **Linux desktop app**.
- The **Linux desktop app** will be delivered through a **Linux shell**, while the macOS Swift/AppKit app remains intact.
- The **Terminal-first MVP** proves the **Linux shell** before browser-pane parity is required.

## Example Dialogue

> **Dev:** "When we say Linux compatibility, are we improving the VM relay?"
> **Domain expert:** "No — here, Linux compatibility means a **Linux desktop app** users can run locally."
>
> **Dev:** "Should we rewrite the macOS app into a shared cross-platform app?"
> **Domain expert:** "No — build a **Linux shell** and reuse portable internals where it is practical."
>
> **Dev:** "Does the first Linux release need embedded browser panes?"
> **Domain expert:** "No — start with a **Terminal-first MVP** and add browser parity later."

## Flagged Ambiguities

- "Linux compatibility" was used ambiguously because the repo already contains Linux relay functionality; resolved: for this initiative it means **Linux desktop app**.
