---
name: zapis
description: Save text to Notly as a note through the Notly MCP server and return a link to it. Use when the user runs /notly:zapis or asks to write something down in Notly ("zapiš do Notly", "save this to Notly").
argument-hint: <text of the note / text poznámky>
---

# Zapiš do Notly — save a note

The text to save is: $ARGUMENTS

If the text is empty, ask the user what to write down and wait for the answer.

## When Notly is not connected (no token)

Do this check FIRST, before anything else. If the Notly MCP tools (server `notly`, e.g. `create_note`,
`create_task`, `list_projects`) are not available in this session, or a Notly tool call fails with an
authentication error (401, "Unauthorized", "invalid token", "needs authentication"), do NOT retry, do
NOT pretend the item was saved and do NOT save it anywhere else. Print this block (keep the links
exactly as they are) and stop:

```
Notly is not connected yet. / Notly zatím není připojené.

1. No account? Sign up / Nemáš účet? Zaregistruj se:
   https://notly.page/register?utm_source=claude-code-plugin&utm_medium=skill
2. Create an API token in Notly (Settings → Claude → Create token) /
   Vytvoř API token v Notly (Nastavení → Claude → Vytvořit token):
   https://notly.page/settings/claude?source=claude-code-plugin&utm_source=claude-code-plugin&utm_medium=skill
3. Store it in your environment / Ulož ho do prostředí (~/.zshrc, ~/.bashrc):
   export NOTLY_API_TOKEN="<your token / tvůj token>"
4. Restart Claude Code, check that `notly` shows as connected in /mcp and run the command again. /
   Restartuj Claude Code, v /mcp ověř, že je server notly připojený, a příkaz zopakuj.
```

Never ask the user to paste the token into this chat and never write a token into a file yourself.

## Saving the note

1. Title: the first line of the text without Markdown markers, at most 100 characters (cut at a word
   boundary). If the text is a single short line, the title is that line.
2. Content: the whole text as Markdown, unchanged (keep code blocks, lists and links).
3. Call the Notly MCP tool `create_note` with `space="personal"`, the title and `content_md`.
   Do not pass `team`, `folder` or `project_key` unless the user explicitly asked for a team wiki
   or a folder.
4. The result contains the note `id`. The link to the note is `https://notly.page/notes/<id>`.
5. Reply in the user's language with one short line, for example:
   `Uloženo do Notly: <title> — https://notly.page/notes/<id>`

If `create_note` fails with any other error, show the error message from Notly as it is and stop.

## Example

`/notly:zapis Poznámka z dnešního refaktoru: AuthMiddleware čte token dvakrát, sjednotit v release 2.4`
→ note "Poznámka z dnešního refaktoru: AuthMiddleware čte token dvakrát, sjednotit v release 2.4"
in the personal space, reply `Uloženo do Notly: … — https://notly.page/notes/<id>`.
