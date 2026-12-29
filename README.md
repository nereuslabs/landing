<div align="center">
  <img src="assets/logo.svg" width="128" height="128" alt="Nereus lighthouse" />

  <h1>Nereus website</h1>

  <p>The project website for Nereus, an open-source, terminal-first programming mentor written in Rust.</p>

  <p>
    <a href="https://nereuslabs.github.io/landing/">Visit the website</a> ·
    <a href="https://github.com/nereuslabs/nereus">Nereus source</a> ·
    <a href="https://github.com/nereuslabs/nereus/releases/tag/v0.3.0">Alpha release</a>
  </p>
</div>

## Try Nereus

The website walks through a scripted example of Socratic feedback. Download the [v0.3.0 alpha](https://github.com/nereuslabs/nereus/releases/tag/v0.3.0) to try the offline terminal demo, which uses a mock exercise runner. Download the archive for your platform and verify it using the matching `.sha256` file from the release.

The separate [browser exercise on `develop`](https://github.com/nereuslabs/nereus/tree/develop/playground) runs a bundled Rust guest through WASI Preview 1 from a local checkout. See the [roadmap](https://github.com/nereuslabs/nereus/blob/develop/docs/ROADMAP.md) for planned work.

## Preview the website

From this repository, start a local server with Python 3 and visit `http://127.0.0.1:8000/`.

```sh
python3 -m http.server --bind 127.0.0.1 8000
```

The website uses HTML, CSS, and JavaScript with no build step. GitHub Pages serves the root of `main`.

## Contribute

Open [website issues](https://github.com/nereuslabs/landing/issues) and target pull requests at `main`. Preview changes locally and check the page on desktop and a narrow viewport. Read the [design notes](DESIGN_NOTES.md) for the visual system and the upstream evidence behind feature descriptions.

## License

The site is [MIT-licensed](LICENSE). The bundled [Host Grotesk](https://github.com/Element-Type/HostGrotesk) typeface is distributed under the [SIL Open Font License](assets/fonts/OFL.txt).
