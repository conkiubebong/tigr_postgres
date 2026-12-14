# Sending a query

```
extended_query(sql: list[int], values: list[Parameter], max_bytes: int) -> list[int]
```

It encodes one batch for a parameterized query and returns the bytes to send, or `[]` if the input is rejected.

- `sql`: the SQL text as bytes, with positional parameters `$1`, `$2`, ... Do not add a terminating zero byte; the module adds it.
- `values`: one `Parameter` per placeholder, in order.
- `max_bytes`: the largest batch you accept, from 38 to 2147483647.

Encode both the SQL and the values in the character encoding of your connection. For UTF-8, `[int(b) for b in text.encode_utf8z()[:-1]]` gives the bytes without the terminator.

## Parameters and NULL

`Parameter(data: list[int], is_null: bool)` holds one value in PostgreSQL text format.

| Value | Constructor |
|---|---|
| text, numbers written as text | `Parameter(bytes, False)` |
| empty string | `Parameter([], False)` |
| SQL NULL | `Parameter([], True)` |

```tigr
from postgres import Parameter, extended_query

def utf8(text: str) -> list[int]:
    return [int(b) for b in text.encode_utf8z()[:-1]]

def main() -> None:
    empty: list[int] = []
    values: list[Parameter] = [Parameter(utf8("Ada"), False), Parameter(empty, True)]
    sql: list[int] = utf8("INSERT INTO users (name, nickname) VALUES ($1, $2)")
    batch: list[int] = extended_query(sql, values, 4096)
    if len(batch) == 0:
        print("rejected")
    else:
        print(len(batch))

main()
```

Always pass values as parameters. Do not paste them into the SQL text.

## Byte limit

The whole batch is `37 + len(sql)` bytes, plus `4 + len(data)` for each parameter (a NULL counts 4). The function returns `[]` when that is more than `max_bytes`.

## What the batch contains

Four messages, in this order:

| Message | Contents |
|---|---|
| Parse | unnamed statement, the SQL, no parameter types declared |
| Bind | unnamed portal and statement, all parameters in text format, default (text) result format |
| Execute | the unnamed portal, no row limit |
| Sync | ends the batch |

No Describe message is sent, so do not expect a row description among the replies.

Next: [Reading replies](frames.md).
