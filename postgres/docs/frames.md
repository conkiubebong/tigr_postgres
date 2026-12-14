# Reading replies

```
frame_size(data: list[int], offset: int, max_bytes: int) -> int
```

It looks at the frame that starts at `data[offset]`: one type byte followed by a 4-byte big-endian length. It does not copy or decode anything.

| Result | Meaning |
|---|---|
| above 0 | a complete frame of this many bytes, type byte included |
| 0 | incomplete, read more and call again |
| -1 | invalid header, frame over the limit, or bad arguments |

`max_bytes` is the largest frame you accept, type byte included, from 5 to 2147483647. A frame whose header announces more than that gives `-1` as soon as the header has arrived.

## Splitting a buffer

The buffer below stands in for bytes read from the server. It holds two complete frames and the start of a third.

```tigr
from postgres import frame_size

def main() -> None:
    buffer: list[int] = [49, 0, 0, 0, 4, 50, 0, 0, 0, 4, 90, 0, 0]
    offset: int = 0
    while True:
        size: int = frame_size(buffer, offset, 65536)
        if size < 0:
            print("bad frame, close the connection")
            return
        if size == 0:
            break
        print(buffer[offset])    # message type: 49, then 50
        offset += size
    print(len(buffer) - offset)    # 3 bytes left for the next read

main()
```

Keep the unread bytes, append what you receive next, and continue from the same place. The payload of a frame starts at `offset + 5` and ends before `offset + size`; decoding it is up to you.
