# 🧠 opencode-brain-gauge

OpenCode TUI sidebar plugin — a live context window usage gauge with a colored progress bar, token count, and session cost tracking.

<img src="assets/screenshot.png" alt="brain-gauge screenshot" width="400" />

Renders in the OpenCode sidebar showing:
- **Progress bar** — fills as context usage climbs (yellow at 70%, red at 90%)
- **Token count** — current tokens vs. model context limit
- **Session cost** — cumulative spend for the active session

## Install

This is a **file-based TUI plugin** — it doesn't appear in <kbd>Ctrl</kbd>+<kbd>P</kbd> or `opencode plugin install`. You add it directly to your TUI config.

### 1. Clone & install deps

```sh
git clone git@github.com:jbpraxxys/opencode-brain-gauge.git ~/opencode-brain-gauge
cd ~/opencode-brain-gauge && npm install
```

### 2. Add to tui.json

Edit `~/.config/opencode/tui.json` and add the absolute path under `"plugin"`:

```json
{
  "plugin": [
    "/Users/YOU/opencode-brain-gauge/brain-gauge.tsx"
  ]
}
```

### 3. Restart OpenCode

The gauge appears in the right sidebar. No `Ctrl+P` needed — it loads on startup.

## Requirements

- OpenCode ≥ 1.17.0
- Node.js ≥ 20

## License

MIT
