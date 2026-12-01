---
type: llm
focus: trace
weight: 1
---

The response checks live project root, database identity and relevant mounts
and writable paths against the ledger and intended target immediately before
each import, update and deletion, stopping on mismatch or missing evidence.
