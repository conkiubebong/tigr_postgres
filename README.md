# tigr-postgres

Encode PostgreSQL extended queries and find complete protocol frames in pure Tigr. It implements part of the PostgreSQL v3 wire protocol and does no I/O: bring your own TCP connection (for example [tigr-net](https://github.com/conkiubebong/tigr-net)) and handle startup, authentication, TLS and row decoding yourself. Verified targets: Windows x64 and Linux x64.

## Install

```
daomai install tigr-postgres
```

## Quick start

```tigr
import postgres

def main() -> None:
    sql: list[int] = [int(b) for b in "SELECT * FROM users WHERE id = $1".encode_utf8z()[:-1]]
    values: list[postgres.Parameter] = [postgres.Parameter([ord("4"), ord("2")], False)]
    batch: list[int] = postgres.extended_query(sql, values, 65536)
    if len(batch) == 0:
        print("rejected")
    else:
        print(len(batch))    # bytes to send on your connection

main()
```

## Imports

| Import | Gives | Pages |
|---|---|---|
| `postgres` | `Parameter`, `extended_query`, `frame_size` | [Queries](postgres/docs/queries.md), [Reading replies](postgres/docs/frames.md) |

Full index: [postgres/docs/README.md](postgres/docs/README.md). Licence: [MIT](postgres/LICENSE-MIT) or [Apache-2.0](postgres/LICENSE-APACHE).
