# cokaf

This repository holds cokaf, a dependency-free TypeScript helper that makes path report on environment files predictable.

cokaf: compact env utility for path report (typescript)


## Links

- [Releases](https://github.com/gomyx/wonul/releases) and [wiki](https://github.com/gomyx/wonul/wiki)

## Install

```sh
npm install github:gomyx/wonul
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cokaf input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that secrets end up in .env files that get committed.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others.

## Example report

```
cokaf: variable 1: ok - .env files have no single standard for quoting or escaping
cokaf: variable 2: fix - secrets end up in .env files that get committed
cokaf: variable 3: ok - multi-line values need quotes and are often mishandled
cokaf: variable 4: warn - duplicate keys silently override earlier ones
cokaf: variable 5: ok - variable expansion like ${VAR} is loader-specific
cokaf: variable 6: fix - export prefixes are accepted by some loaders and not others
cokaf: variable 7: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
