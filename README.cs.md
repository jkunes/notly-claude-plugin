# Notly v Claude Code

[English](README.md)

Ukládej poznámky a úkoly do [Notly](https://notly.page/cs/claude-code?utm_source=claude-code-plugin&utm_medium=readme)
přímo z Claude Code. Plugin připojí MCP server Notly a přidá dva příkazy.

## Instalace

```sh
claude plugin marketplace add jkunes/notly-claude-plugin
```

Pak v Claude Code:

```
/plugin install notly@notly
```

## Připojení účtu

1. Ještě nemáš účet? [Zaregistruj se](https://notly.page/register?utm_source=claude-code-plugin&utm_medium=readme).
2. [Vytvoř API token](https://notly.page/settings/claude?source=claude-code-plugin&utm_source=claude-code-plugin&utm_medium=readme)
   (Nastavení → Claude → Vytvořit token).
3. Ulož ho do profilu shellu (`~/.zshrc`, `~/.bashrc`) a restartuj Claude Code:

   ```sh
   export NOTLY_API_TOKEN="<tvůj token>"
   ```

4. Spusť `/mcp` — server `notly` je připojený.

Token zůstává u tebe v počítači. Claude Code ho čte z prostředí a posílá jen na
`https://notly.page/mcp`. Zrušit ho můžeš kdykoli v Notly v Nastavení → Claude.

## Použití

```
/notly:zapis Poznámka z refaktoru: AuthMiddleware čte token dvakrát, sjednotit ve verzi 2.4
```

Vytvoří poznámku v osobním prostoru a odpoví odkazem na ni.

```
/notly:ukol TODO: přepsat auth middleware před releasem, do pátku, projekt WEB
```

Vytvoří úkol v projektu `WEB` s termínem v pátek a odpoví jeho kódem a odkazem. Když projekt
v textu není, použije tvůj jediný projekt, nebo se zeptá, do kterého.

Bez tokenu příkazy neselžou potichu: vypíšou kroky výš.

Kromě dvou příkazů máš v relaci všechny nástroje MCP serveru Notly — řekni Claudovi, ať prohledá
poznámky, vypíše otevřené úkoly nebo úkol upraví.

## Soubory

| Soubor | Co to je |
| --- | --- |
| `.claude-plugin/marketplace.json` | marketplace `notly` s jedním pluginem |
| `.claude-plugin/plugin.json` | manifest pluginu `notly` |
| `.mcp.json` | MCP server Notly (`https://notly.page/mcp`, token z `NOTLY_API_TOKEN`) |
| `skills/zapis/SKILL.md` | `/notly:zapis` — zapsat poznámku |
| `skills/ukol/SKILL.md` | `/notly:ukol` — založit úkol |

[Víc o Notly v Claude Code](https://notly.page/cs/claude-code?utm_source=claude-code-plugin&utm_medium=readme) ·
[Ceník](https://notly.page/cs/cenik?utm_source=claude-code-plugin&utm_medium=readme) ·
Licence MIT
