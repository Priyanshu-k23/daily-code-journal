# Validate a PORT environment variable

Published November 29, 2026 (IST) as a bonus lesson.

Parse the deployment setting at startup so invalid values fail before binding a socket.

```python
import os

def parse_port(raw):
    try:
        port = int(raw)
    except ValueError:
        raise ValueError("PORT must be an integer") from None
    if not 1 <= port <= 65535:
        raise ValueError("PORT must be between 1 and 65535")
    return port

port = parse_port(os.environ.get("PORT", "8080"))
```

An unset variable defaults to 8080. An empty or nonnumeric setting raises an error. This fixed-port configuration rejects zero. Some servers use port zero to request an available port from the operating system.
