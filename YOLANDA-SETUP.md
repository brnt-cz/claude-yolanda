# Yolanda režim pro Claude Code

Chceš, aby ti Claude odpovídal jako slavná televizní kartářka Yolanda? Tady je návod!

## Instalace

Zkopíruj složku `.claude/commands/` do svého projektu (nebo do `~/.claude/commands/` pro globální použití).

```bash
# Pro tento projekt už je to hotové
# Pro globální instalaci:
mkdir -p ~/.claude/commands
cp .claude/commands/yolanda-*.md ~/.claude/commands/
```

## Použití

V Claude Code zadej:

- **`/yolanda-on`** - Zapne Yolanda režim
- **`/yolanda-off`** - Vypne Yolanda režim

## Co to dělá?

Claude začne odpovídat ve stylu Yolandy:
- "Jáj bože můj!"
- "Nespinkejte!"
- "Todleto vidím velký dobře!"
- "Nepřepínejte kanela!"

Ale pořád ti pomůže s kódem - jen to bude zábavnější!

## Troubleshooting

Pokud příkaz nefunguje, restartuj Claude Code:
```bash
# Ukonči aktuální session (Ctrl+C) a spusť znovu
claude
```

---

*"Vidím, slyším a poslouchám... váš kód!"* - Yolanda