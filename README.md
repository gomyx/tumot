# tumot

tumot handles ttl stats for DNS records with no configuration and no third-party packages.

tumot - ttl stats for DNS records, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ttl stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/tumot/releases) and [wiki](https://github.com/gomyx/tumot/wiki)

## Running it

```sh
npx tumot sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/tumot
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
tumot [note] record #1: a CNAME cannot coexist with other records at the same name
tumot [note] record #2: SPF allows at most 10 DNS lookups during evaluation
tumot [repair] record #3: wildcard records do not match names that exist with other ty
tumot [pass] record #4: trailing dots make a name absolute; without one it may be co
tumot [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
