# jinon

jinon is a small TypeScript tool for overlap win on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

jinon: compact cron utility for overlap win (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/jinon/releases)
- [Wiki](https://github.com/fehoz/jinon/wiki)

## Usage

```sh
npx jinon input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because daylight-saving transitions can skip or repeat a scheduled hour. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Install

```sh
npm install github:fehoz/jinon
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.
- Time zones must be explicit or the host clock decides.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
jinon: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
jinon: expression 2: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
jinon: expression 3: fix - quiet hours spanning midnight need wrap-around logic
jinon: expression 4: ok - @reboot and other macros are not portable across schedulers
jinon: expression 5: warn - time zones must be explicit or the host clock decides
jinon: expression 6: fix - some implementations accept seconds as a sixth field and oth
jinon: expression 7: fix - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- unreleased: initial version.
