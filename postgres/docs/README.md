# tigr_postgres documentation

- [Sending a query](queries.md): parameters, NULL, byte limits and what the batch contains.
- [Reading replies](frames.md): splitting a receive buffer into frames.
- [Troubleshooting](troubleshooting.md): why you got `[]`, `0` or `-1`.

Bytes are a `list[int]`. The module builds and measures bytes only.

## What you have to provide

The module has no sockets, startup or authentication messages, TLS, character set handling or decoding of reply contents. Your connection must already be set up and ready for a query before you send a batch.

## Platforms

The verified targets are Windows x64 and Linux x64. Other targets, including Android ARM64, are not supported as far as has been verified.

## Where the code is

Everything is in [`__init__.tg`](../__init__.tg). The [module map](../MODULE_MAP.md) lists the public names.
