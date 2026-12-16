# lenuz

A tiny TypeScript checker: duration prop for calendar files, readable in one sitting.

Duration prop checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about duration prop
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/lenuz/releases) and [wiki](https://github.com/tahuq/lenuz/wiki)

## Setup

```sh
npm install github:tahuq/lenuz
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx lenuz sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: lines longer than 75 octets must be folded; and separately, UID collisions make clients merge unrelated events.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Example run

```
[WARN] lenuz event=1 lines longer than 75 octets must be folded
[OK] lenuz event=2 UID collisions make clients merge unrelated events
[WARN] lenuz event=3 recurrence rules with time zones expand differently across D
[FIXABLE] lenuz event=4 VTIMEZONE blocks can disagree with the current IANA rules
[OK] lenuz event=5 all-day events use DATE values, not midnight date-times
[FIXABLE] lenuz event=6 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
