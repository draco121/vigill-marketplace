# vigill for Claude Code

vigill is memory for coding agents. It records your Claude Code sessions,
learns short notes from them (decisions, rules, traps, handoffs), and
briefs every new session with what matters for the repository you are in.

This plugin connects Claude Code to the vigill client on your machine:

- **Hooks** send each session event to `vigill-hook`.
- **MCP server** `vigill mcp` gives the agent `recall`, `history`,
  `remember` and `correct`.
- **Skills**: `brief-me`, `what-did-we-decide`, `reviewer-handoff`.

## Install

1. Install the vigill client and sign in: see
   https://vigill.dev/docs/install-claude-code. The plugin needs `vigill` and
   `vigill-hook` on your PATH. Without them the hooks do nothing.
2. In Claude Code:

   ```
   /plugin marketplace add draco121/vigill-marketplace
   /plugin install vigill@vigill
   ```

Use either this plugin or `vigill install`, not both: both add the same
hooks. When this plugin is installed, `vigill install` asks whether to
replace it or stop (`vigill install --replace` replaces without asking).

## Privacy

Secrets are replaced with placeholders on your machine before anything is
uploaded. See https://vigill.dev/security.
