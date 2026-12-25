---
'@modelcontextprotocol/sdk': patch
---

`server.tool(name, schema, {}, handler)` no longer registers the empty annotations object as the handler, which made every call fail with "typedHandler is not a function".
