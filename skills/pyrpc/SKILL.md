---
name: pyrpc
description: Build and debug a pyRPC API from Python (FastAPI, Flask, Django, ASGI) and TypeScript (React, Next.js, Vue, Svelte, vanilla). Use when adding @rpc procedures or @model types, mounting an adapter, wiring pyrpc dev or pyrpc.json, connecting @pyrpc/client, or fixing generated __pyrpc.ts contracts and JSON-RPC errors.
license: MIT
compatibility: Python 3.11+ with uv, plus Node 20+ when a TypeScript frontend is involved.
---

# pyRPC

pyRPC turns Python functions into a JSON-RPC API and generates a TypeScript
contract for it. The docs are the source of truth; this skill is the short
decision layer in front of them. Read
[the docs](https://www.pyrpc.com/docs) before changing anything unusual.

Answer these four questions before writing code:

1. **Which Python framework runs the server?** FastAPI, Flask, Django, or plain
   ASGI. It picks the install extra and the `mount_*` call.
2. **Which frontend calls it?** React, Next.js, Vue, Svelte, or a plain
   TypeScript client. It picks the npm package and the client factory.
3. **Is there a frontend at all?** A Python-only consumer needs no codegen and
   no `__pyrpc.ts`. Do not add one.
4. **Does `pyrpc.json` already exist?** If it does, do not rewrite it by hand;
   `pyrpc dev` owns that file.

## Setup

```bash
uv add "pyrpc-core[fastapi]"   # or [flask], or [django]
pyrpc dev                      # wizard on first run, writes pyrpc.json
```

Install one adapter extra, for the framework the project already runs. `pyrpc
dev` starts the framework's native dev server, writes `__pyrpc.ts` into each
client root, and regenerates it on every `.py` save.

## Procedures

```python
from pyrpc_core import rpc, model

@model
class User:
    name: str
    age: int

@rpc.query
def get_user(user_id: int) -> User:
    return User(name="Ada", age=36)

@rpc.mutation
def rename(user_id: int, name: str) -> User:
    return User(name=name, age=36)
```

Mount it once, after the procedures are registered:

```python
from pyrpc_fastapi import mount_fastapi   # or pyrpc_flask, pyrpc_django
mount_fastapi(app)
```

## Rules that prevent the common failures

- **Import the module that holds the decorators.** `@rpc` registers at import
  time. Django needs `from . import views` in `urls.py`, and
  `backend.types_module` set to that module.
- **Use `@model` for anything crossing the boundary**, not a bare dataclass,
  `TypedDict`, or `NamedTuple`. It is what codegen turns into an interface.
- **Never edit `__pyrpc.ts`.** It is generated output. Change the procedure,
  then let `pyrpc dev` or `pyrpc codegen` rewrite it.
- **Supply exactly one terminating link** (`httpBatchLink` or `httpLink`) on the
  TypeScript client. Zero or two is a configuration error.
- **Do not hand-write an RPC route.** No custom FastAPI router, Flask blueprint,
  or Django view. The adapter is one function call that adds `POST /rpc` and
  `GET /rpc`.
- **Do not add MCP tooling unless it is asked for.** The local project MCP is a
  separate install (`pyrpc-core[mcp]`), not part of a normal app setup.

## Client

```ts
import { createClient, httpBatchLink } from "@pyrpc/client"
import type { Types } from "@pyrpc/types"

export const api = createClient<Types>({
  links: [httpBatchLink({ url: "http://localhost:8000" })],
})
```

## Where to look

| Topic | Docs |
|---|---|
| Install, extras, `pyrpc.json`, `dev` flags | https://www.pyrpc.com/docs/get-started/installation |
| Procedures, validation, errors, routers | https://www.pyrpc.com/docs/server |
| FastAPI, Flask, Django, ASGI mounts | https://www.pyrpc.com/docs/server/adapters |
| TypeScript client, links, framework hooks | https://www.pyrpc.com/docs/client |
| Errors and codes | https://www.pyrpc.com/docs/reference/error-handling |
| Local and hosted MCP servers | https://www.pyrpc.com/docs/ai-resources/mcp |
| This skill pack | https://www.pyrpc.com/docs/ai-resources/skills |
