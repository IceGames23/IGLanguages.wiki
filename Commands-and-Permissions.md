# 📜 Commands & Permissions

## Commands

| Command | Alias | Description | Permission |
| :--- | :--- | :--- | :--- |
| `/lang help` | `/iglanguages` | Shows the help menu. | None |
| `/lang set <lang>` | | Sets your personal language. | None |
| `/lang list` | | Lists installed languages. | None |
| `/lang auto` | | Auto-detects your language. | None |
| `/lang get [player]` | | Checks a player's current language. | `iglanguages.admin` |
| `/lang reload` | | Reloads config and language files. | `iglanguages.admin` |

All commands also work with these aliases: `langs`, `iglang`, `iglangs`, `iglanguages`.

## Permissions

| Permission | Description |
| :--- | :--- |
| `iglanguages.admin` | Grants access to all administrative commands (`reload`, `get`, `set <player>`). |
| `iglanguages.updatechecker` | Receives update notifications on join. |

> **Note:** Players without `iglanguages.admin` can still use `/lang set`, `/lang list`, and `/lang auto` for themselves.

---

**Next:** [[Formatting-and-Colors]]
