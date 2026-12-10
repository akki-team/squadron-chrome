# Claude in Chrome for Squadron

Squadron starts Claude Code without `--chrome`, so its agents have no `mcp__claude-in-chrome__*` tools. This extension adds `--chrome` to the command line of every agent.

## Use

1. Install the [Claude in Chrome](https://claude.ai/chrome) extension and sign in to claude.ai with the same account as Claude Code.
2. Install this extension in Squadron and allow it.
3. Start or restart an agent: agents already running keep their command line.

With Chrome closed or the extension not connected, agents start as usual; a Chrome tool then answers that the browser extension is not connected.

## What it asks Squadron for

- `--chrome` on the Claude Code command line of every agent, once you allow it.

Needs Squadron 0.38.0 or later.
