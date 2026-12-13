# Структура `.orch/` в проекте

```
.orch/
├── tasks/
│   └── T-001/
│       ├── brief.md      # бриф (пишет DSH до делегирования)
│       ├── result.md     # ответ исполнителя + ссылки на артефакты
│       └── review.md     # замечания одним пакетом / отчёт ревьюера
└── ledger.jsonl          # одна строка на каждый вызов линии
```

Правила:

- `.orch/` коммитится, если в нём нет секретов и временных данных; иначе добавь в `.gitignore` и храни как локальный чекпоинт.
- `brief.md` не переписывается задним числом: новая версия — новый файл `brief.v2.md`.
- `result.md` — не весь транскрипт, а выжимка: статус, файлы, проверки, риски.
- `ledger.jsonl` — по одной строке на вызов; шаблон в `.orch/templates/ledger-entry.json` (ставится `adopt.sh`).
- Следующая сессия читает `brief.md` + `result.md` + `ledger.jsonl`, а не историю чата.

## Пример ledger

```json
{"ts":"2026-01-01T12:00:00Z","task":"T-001","lane":"local","model":"local-model","status":"SUCCESS","duration_s":3.2,"tokens_in":1200,"tokens_out":300,"accepted":true,"rework":0}
{"ts":"2026-01-01T12:05:00Z","task":"T-001","lane":"antigravity","model":"gemini-4-carbon-medium","status":"SUCCESS","duration_s":42.5,"tokens_in":13472,"tokens_out":405,"accepted":false,"rework":1}
```
