# Linux Desktop Shell Uses Tauri/WebView

cmux will add Linux desktop support as a separate Tauri/WebView shell rather than rewriting the existing Swift/AppKit macOS app into a shared desktop codebase. This prioritizes delivery speed and reuse of portable internals while preserving the macOS app, accepting that the Linux shell will not have the same fully native AppKit implementation style.

## Considered Options

- Tauri/WebView shell: selected for fast Linux desktop delivery, Rust integration, WebKitGTK availability, and lower weight than Electron.
- GTK/libadwaita shell: rejected for now because custom split/tab polish and cross-desktop fit would likely take longer.
- Qt shell: rejected for now because it adds a separate widget/browser ecosystem and packaging/licensing complexity.
- Electron shell: rejected because it conflicts with cmux's low-memory, non-Electron product positioning.
- Shared app rewrite: rejected because it risks destabilizing the existing macOS app before Linux value is proven.
