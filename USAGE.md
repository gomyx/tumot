# Using tumot

This usage guide shows how to run tumot on DNS records, from a one-off ttl stats check to a step in a CI job.

```sh
npx tumot sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
