# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `shinsuu` | `value_index` | `retsu::index_of_at` | 0.1.3 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `shinsuu` | 進数 | base conversion + checksums — to_hex, from_base | 2026-08-01 | RENAMED-FROM `fugou` | 符号 is the standard word for *sign* (符号付き整数) and sibling `kazu` already ships `sign`/`abs` — the name pointed at another package's job. **Dissent (1 of 3):** `luhn_valid`/`digit_sum` are fixed-decimal, so 進数 under-covers ~2 of 11 functions |
