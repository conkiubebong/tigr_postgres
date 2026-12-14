# Troubleshooting

## `extended_query` returns `[]`

The function does not say which check failed. Check these:

- `sql` is empty.
- `max_bytes` is below 38 or above 2147483647.
- The batch is larger than `max_bytes`. See [Byte limit](queries.md#byte-limit).
- There are more than 65535 values.
- A byte of the SQL or of a value is outside 1 to 255. A zero byte is rejected, so remove the terminator that `encode_utf8z` adds.
- A NULL parameter has non-empty `data`.

The number of values is not compared with the placeholders in the SQL.

## `frame_size` keeps returning `0`

The frame is not complete yet. Append more received bytes to the same buffer and call again with the same `offset`.

## `frame_size` returns `-1`

- `offset` is negative or past the end of `data`.
- `max_bytes` is below 5 or above 2147483647.
- The type byte is outside 1 to 255, or a length byte is outside 0 to 255.
- The length field is below 4.
- The frame is larger than `max_bytes`.
