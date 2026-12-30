# Nereus website design notes

## Visual system

- The Neo Brutalism layout uses square corners, strong abyss-ink outlines, and hard offset shadows. The CSS in [`assets/css/neo-brutalism.css`](assets/css/neo-brutalism.css) defines the All Sea palette and design tokens.
- Self-hosted Host Grotesk sets the display and body text. Code and terminal output use the system monospace stack.
- The [lighthouse](assets/logo.svg) matches the [upstream Nereus asset](https://github.com/nereuslabs/nereus/blob/main/assets/logo.svg).
- The hero plays a scripted ownership exercise with a compiler error, a Socratic question, and a passing revision. Playback can be paused or replayed. Reduced-motion mode shows a static frame.
- [`assets/js/main.js`](assets/js/main.js) defines the terminal frames and the data for the roadmap. Check keyboard navigation, focus visibility, reduced motion, and narrow-screen layout when editing them.

## Feature status and upstream evidence

| Area | Evidence and scope |
| --- | --- |
| Released terminal alpha | [v0.3.0](https://github.com/nereuslabs/nereus/releases/tag/v0.3.0) publishes Apple Silicon macOS, Linux x86-64, and Windows x86-64 archives. The [tagged CLI](https://github.com/nereuslabs/nereus/blob/v0.3.0/crates/nereus-cli/src/lib.rs) starts a learning session with a mock runner, offers a deterministic offline demo, and uses OpenRouter when configured with an API key. |
| Terminal cockpit | The [tagged Ratatui crate](https://github.com/nereuslabs/nereus/tree/v0.3.0/crates/nereus-tui) contains the cockpit components. The [offline cockpit command on `develop`](https://github.com/nereuslabs/nereus/blob/develop/crates/nereus-cli/src/cockpit.rs) opens a static Rust review in a terminal. The landing page plays a scripted ownership walkthrough. |
| Released Wasmtime runner | The [tagged runner](https://github.com/nereuslabs/nereus/blob/v0.3.0/crates/nereus-sandbox/src/wasm.rs) compiles Rust via local `rustc` for `wasm32-wasip1` and runs it with guest memory and fuel limits. Missing-toolchain fallbacks can return without executing. This runner is separate from the CLI's default mock and the native runner. |
| Rust workspace on `develop` | [`nereus-core`](https://github.com/nereuslabs/nereus/tree/develop/crates/nereus-core) defines domain models and learning states, [`nereus-engine`](https://github.com/nereuslabs/nereus/tree/develop/crates/nereus-engine) implements session orchestration, and [`nereus-agents`](https://github.com/nereuslabs/nereus/tree/develop/crates/nereus-agents) contains six teaching roles. The [LLM](https://github.com/nereuslabs/nereus/tree/develop/crates/nereus-llm), [terminal](https://github.com/nereuslabs/nereus/tree/develop/crates/nereus-tui), and [SQLite](https://github.com/nereuslabs/nereus/tree/develop/crates/nereus-storage) crates provide supporting implementations. |
| Browser preview on `develop` | The [standalone browser exercise](https://github.com/nereuslabs/nereus/tree/develop/playground) runs the repository's Rust `checked_add` guest against three preset cases. The website's terminal demo uses scripted playback. Upstream [CI](https://github.com/nereuslabs/nereus/blob/develop/.github/workflows/ci.yml) runs browser tests on pull requests. |
| Planned work | The [upstream roadmap](https://github.com/nereuslabs/nereus/blob/develop/docs/ROADMAP.md) tracks work in progress and future work, including distributed collaboration and voice exploration. |
