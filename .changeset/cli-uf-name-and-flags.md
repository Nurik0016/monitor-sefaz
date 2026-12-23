---
'@monitor-sefaz/cli': minor
---

- `status` e `watch` aceitam o nome do estado (com ou sem acento) e `SEFAZ-XX`, além da sigla.
- `status` recusa opções exclusivas do `watch` (`--interval`, `--until-ok` e `--max-wait`) com código `1` e informa que valem só no `watch`.
