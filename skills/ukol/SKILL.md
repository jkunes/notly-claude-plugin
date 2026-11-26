---
name: ukol
description: Create a task in Notly through the Notly MCP server — with the project and due date taken from the text when they are there — and return a link to it. Use when the user runs /notly:ukol or asks to add a task or TODO to Notly ("zapiš si úkol", "add a task to Notly").
argument-hint: <task text, optional project and due date / text úkolu, případně projekt a termín>
---

# Úkol do Notly — create a task

The task text is: $ARGUMENTS

If the text is empty, ask the user what the task is and wait for the answer.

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

## Creating the task

1. Call the Notly MCP tool `list_projects` and pick the project:
   - if the text names a project (its key such as `WEB`, case-insensitive, or its name), use it;
   - otherwise, if the user has exactly one project, use it;
   - otherwise ask which project to use and list the project keys and names. Never guess.
   If the user has no project, tell them to create one in Notly (or offer to call `create_project`)
   and stop until they answer.
2. Due date: if the text contains a date or a deadline ("zítra", "do pátku", "15. 12.", "by Friday",
   "2026-12-15"), convert it to `YYYY-MM-DD` relative to today's date. A deadline without a date
   ("před releasem", "before the release") is NOT a due date — leave it in the description and do not
   invent one. A past date is a mistake: ask instead of saving it.
3. Title: the task itself, short (at most 100 characters), without the project and the date phrase
   and without a leading "TODO:".
4. Description: the original text unchanged.
5. Priority: `high` only when the text says it is urgent ("urgentní", "ASAP", "hoří"), otherwise
   leave the default.
6. Call `create_task` with `project_key`, `title`, `description` and, when found, `due_date`.
7. The result contains the task `code` (for example `WEB-042`). The link is
   `https://notly.page/tasks/<code>`.
8. Reply in the user's language with one short line: code, title, due date (if any) and the link, e.g.
   `Úkol WEB-042 „Přepsat auth middleware“ (termín 2026-11-27) — https://notly.page/tasks/WEB-042`

If `create_task` fails with any other error, show the error message from Notly as it is and stop.

## Example

`/notly:ukol zapiš si TODO: přepsat auth middleware před releasem, do pátku, projekt WEB`
→ task "Přepsat auth middleware" in project WEB with the due date of the coming Friday; "před
releasem" stays in the description.
