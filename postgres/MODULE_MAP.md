# Module map

Public API and dependency map for **tigr-postgres**, checked against `__init__.tg`.

- Distribution/import identifiers: `postgres`

## Capabilities

Install with `daomai install tigr-postgres`. Imports: `postgres`. No external Tigr packages. Verified targets: Windows x64 and Linux x64. See the [documentation](docs/README.md).

| Task | Public API | Source owner |
| --- | --- | --- |
| Encode an unnamed PostgreSQL Parse, Bind, Execute and Sync batch with text or NULL parameters | `Parameter`, `extended_query` | `__init__.tg` |
| Find the size of a complete reply frame in a caller-owned byte buffer | `frame_size` | `__init__.tg` |

The caller owns sockets, authentication, session encoding, TLS and row decoding.

## Source ownership

- `__init__.tg`

## Public API

- `__init__.tg` — `Parameter(data: list[int], is_null: bool)`
- `__init__.tg` — `extended_query(sql: list[int], values: list[Parameter], max_bytes: int)`
- `__init__.tg` — `frame_size(data: list[int], offset: int, max_bytes: int)`

## Dependencies

- No import edges found.
