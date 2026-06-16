# 🧠 opencode-brain-gauge

OpenCode TUI sidebar plugin — a live context window usage gauge with a colored progress bar, token count, and session cost tracking.

<img src="assets/screenshot.png" alt="brain-gauge screenshot" width="400" />

Renders in the OpenCode sidebar showing:
- **Progress bar** — fills as context usage climbs (yellow at 70%, red at 90%)
- **Token count** — current tokens vs. model context limit
- **Session cost** — cumulative spend for the active session

## Install

### From OpenCode

Press <kbd>ctrl</kbd>+<kbd>p</kbd> → "Install Plugin" → `opencode-brain-gauge`

### From CLI

```sh
opencode plugin --global opencode-brain-gauge
```

### From tui.json (local file)

```json
{
  "plugin": ["/path/to/opencode-brain-gauge/brain-gauge.tsx"]
}
```

## Requirements

- OpenCode ≥ 1.17.0
- Node.js ≥ 20

## License

MIT
