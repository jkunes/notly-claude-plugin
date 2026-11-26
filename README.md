# Notly for Claude Code

[Česky](README.cs.md)

Save notes and tasks to [Notly](https://notly.page/claude-code?utm_source=claude-code-plugin&utm_medium=readme)
straight from Claude Code. The plugin connects the Notly MCP server and adds two commands.

## Install

```sh
claude plugin marketplace add jkunes/notly-claude-plugin
```

Then, in Claude Code:

```
/plugin install notly@notly
```

## Connect your account

1. No account yet? [Sign up](https://notly.page/register?utm_source=claude-code-plugin&utm_medium=readme).
2. [Create an API token](https://notly.page/settings/claude?source=claude-code-plugin&utm_source=claude-code-plugin&utm_medium=readme)
   (Settings → Claude → Create token).
3. Put it in your shell profile (`~/.zshrc`, `~/.bashrc`) and restart Claude Code:

   ```sh
   export NOTLY_API_TOKEN="<your token>"
   ```

4. Run `/mcp` — the `notly` server shows as connected.

The token stays on your machine. Claude Code reads it from the environment and sends it only to
`https://notly.page/mcp`. Revoke it any time in Notly under Settings → Claude.

## Use

```
/notly:zapis Refactoring note: AuthMiddleware reads the token twice, merge it in 2.4
```

Creates a note in your personal space and replies with a link to it.

```
/notly:ukol TODO: rewrite the auth middleware before the release, by Friday, project WEB
```

Creates a task in project `WEB` with Friday as the due date and replies with its code and link.
Without a project in the text it uses your only project or asks which one.

Without a token the commands do not fail silently: they print the steps above.

Beyond the two commands, every Notly MCP tool is available in the session — ask Claude to search
your notes, list open tasks or update a task.

## Files

| File | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | the `notly` marketplace with one plugin |
| `.claude-plugin/plugin.json` | the `notly` plugin manifest |
| `.mcp.json` | the Notly MCP server (`https://notly.page/mcp`, token from `NOTLY_API_TOKEN`) |
| `skills/zapis/SKILL.md` | `/notly:zapis` — save a note |
| `skills/ukol/SKILL.md` | `/notly:ukol` — create a task |

[More about Notly in Claude Code](https://notly.page/claude-code?utm_source=claude-code-plugin&utm_medium=readme) ·
[Pricing](https://notly.page/pricing?utm_source=claude-code-plugin&utm_medium=readme) ·
License MIT
