+++
date = "2026-12-04T14:39:05+08:00"
draft = true
title = "Distinguish no responders from reply deadlines in nats.py"
author = "Zhang Bo"
categories = ["Engineering", "Guest Post", "Community"]
tags = ["NATS", "Python", "Request-Reply"]
+++

I develop the [EasyDown API](https://easydown.org/docs/en/api), which resolves public media URLs. In a preview workflow, a request can fail because no worker is available or because a worker accepts it and doesn't reply before the caller's deadline. I built a small nats.py experiment to reproduce both outcomes with synthetic media metadata.

I tested it with NATS Server 2.15.3 and nats-py 2.17.0. Start `nats-server -a 127.0.0.1 -p 4222` in one terminal, install `nats-py==2.17.0` in a Python environment, and run this script.

```python
import asyncio
import json
import os

import nats
from nats.errors import NoRespondersError, TimeoutError


async def lookup(client, subject):
    try:
        reply = await client.request(subject, b'{"assetId":"clip-demo"}', timeout=0.5)
    except NoRespondersError:
        return "no-worker", None
    except TimeoutError:
        return "reply-deadline", None
    return "ok", json.loads(reply.data)


async def main():
    port = int(os.environ.get("NATS_DEMO_PORT", "4222"))
    client = await nats.connect(f"nats://127.0.0.1:{port}")
    silent_received = asyncio.Event()

    async def reply(message):
        await message.respond(b'{"durationMs":4200}')

    async def receive_without_reply(_message):
        silent_received.set()

    try:
        await client.subscribe("demo.preview.ready", cb=reply)
        await client.subscribe("demo.preview.silent", cb=receive_without_reply)
        await client.flush()

        assert await lookup(client, "demo.preview.missing") == ("no-worker", None)
        assert await lookup(client, "demo.preview.silent") == ("reply-deadline", None)
        assert silent_received.is_set()
        assert await lookup(client, "demo.preview.ready") == ("ok", {"durationMs": 4200})
        print("Three cases passed: no worker, reply deadline, and successful reply.")
    finally:
        await client.close()


if __name__ == "__main__":
    asyncio.run(main())
```

The missing subject raises `NoRespondersError`. The silent subscriber sets an event to prove it received the request, then leaves the caller waiting until `TimeoutError`. The ready subscriber replies with the duration. `flush()` ensures the server has processed both subscriptions before the assertions run.

A reply deadline tells the caller that no reply arrived in time. Keep that outcome distinct from a subject with no responders. When a worker can trigger a metered or side-effecting action, decide whether a retry is safe using the application's idempotency rules.
