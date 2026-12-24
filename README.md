# tumot

I wrote tumot after the third time lang attr in HTML pages broke a release; it is one TypeScript file.

tumot - lang attr for HTML pages, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

The short version: relative links resolve against the base element when one is present. Also, browsers repair broken markup differently than strict parsers.

## Running it

```sh
npx tumot sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.html"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Heading levels are often skipped, which hurts navigation for screen readers.
- Inline event handlers block a strict content security policy.
- A canonical link only helps when it points to a reachable page.
- The lang attribute affects hyphenation and screen reader voice.

## Getting it

```sh
npm install github:gomyx/tumot
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N pages |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing page get fixed first.

## Notes on HTML pages

Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice.

## Sample output

```
tumot [pass] page #1: relative links resolve against the base element when one is 
tumot [pass] page #2: browsers repair broken markup differently than strict parser
tumot [pass] page #3: heading levels are often skipped, which hurts navigation for
tumot [repair] page #4: inline event handlers block a strict content security policy
tumot [note] page #5: a canonical link only helps when it points to a reachable pa
tumot [pass] page #6: the lang attribute affects hyphenation and screen reader voi
tumot [note] page #7: relative links resolve against the base element when one is 
tumot [repair] page #8: browsers repair broken markup differently than strict parser
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- main: work in progress.
