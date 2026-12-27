# anvo007/soccer-guess

Guess the footballer from clues — a playable soccer game for DeepSeek Harness.

A pnpm workspace of DeepSeek Harness plugin bundles. Every folder under `plugins/` is an independent bundle package: it carries its own `package.json` (declaring `dsh.bundle.patch`), its `cordis.patch.yml`, and its sources.

## Install a plugin with DeepSeek Harness

Each plugin installs from this repository with the repository URL plus a `#path:` subdirectory spec:

1. Open DeepSeek Harness and go to **Plugins** (the Plugin Manager).
2. Choose **Add plugin** and paste the plugin's install spec:

   - **@local/soccer-guess** v1.0.0 — `github:anvo007/soccer-guess#path:/plugins/soccer-guess-bundle`

   The plain repository URL https://github.com/anvo007/soccer-guess lists every plugin; the spec above selects one package inside the workspace.

3. When the install finishes, the plugin's rows are active and it is ready to use.

## Plugins

### @local/soccer-guess v1.0.0

Guess the footballer from clues — a playable soccer game for DeepSeek Harness.

- **Directory:** `plugins/soccer-guess-bundle/`
- **Type:** Web panel bundle (Host + Client) · game
- **Install:** `github:anvo007/soccer-guess#path:/plugins/soccer-guess-bundle`
- **Playable page:** https://anvo007.github.io/soccer-guess/games/soccer-guess-bundle/index.html

## Workspace layout

- docs/
  - games/
    - soccer-guess-bundle/
      - game.js
      - index.html
  - index.html
- plugins/
  - soccer-guess-bundle/
    - locale/
      - de.json
      - en.json
      - es.json
      - fr.json
      - ja.json
      - pt.json
      - ru.json
      - zh.json
    - client.js
    - cordis.patch.yml
    - icon.svg
    - index.js
    - package.json
- .gitignore
- pnpm-workspace.yaml
- README.md

## Working on this workspace

The repository is an official pnpm workspace: run `pnpm install` at the root to link every `plugins/*` package, and `pnpm -C plugins/<name> …` to work on one bundle.

---

Published with the DeepSeek Harness **plugin-publisher-v2** plugin.
