StandardAPI Resource Interface

| PATH | SQL | RESULT |
|------|-----|--------|
| `/models` | `SELECT * FROM models` | `[{ id: 1 }, { id: 2 }]` |
| `/models?limit=1` | `SELECT * FROM models LIMIT 1` | `[{ id: 1 }]` |
| `/models?offset=1` | `SELECT * FROM models OFFSET 1` | `[{ id: 2 }]` |


