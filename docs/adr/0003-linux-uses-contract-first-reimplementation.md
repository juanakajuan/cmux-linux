# Linux Uses Contract-First Reimplementation

The Linux shell will preserve cmux behavior contracts while reimplementing platform runtime code where direct reuse is impractical. This avoids forcing the AppKit/Darwin-heavy Swift app into Linux, avoids a premature shared Rust core rewrite, and keeps compatibility focused on user-visible behavior: config, CLI/socket automation, terminal sessions, shortcuts, and notifications.

## Considered Options

- Contract-first reimplementation: selected because the existing macOS app is tightly coupled to SwiftUI, AppKit, WebKit, Metal, Darwin, and macOS packaging.
- Port Swift packages: rejected as the default because only some pure packages are likely to be portable without dragging in Apple platform assumptions.
- Extract a shared Rust core: rejected for the MVP because it expands scope before Linux value is proven.
- Duplicate freely: rejected because it would let Linux behavior drift from cmux scripts, docs, and user expectations.
