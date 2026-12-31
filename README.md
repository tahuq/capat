# capat

capat exists because version sort on UUIDs and IDs kept going wrong in our scripts.

Version sort checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/capat/releases) and [wiki](https://github.com/tahuq/capat/wiki)

## The problem

What goes wrong in practice: ULIDs use Crockford base32 and sort lexically by time; and separately, UUID version 7 is time-ordered, version 4 is random.

## Quick start

```sh
npx capat sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Byte order of UUIDs differs in some Microsoft formats.
- The nil UUID (all zeros) often slips through validation.
- Some systems store UUIDs with braces or without hyphens.
- Uppercase and lowercase hex forms denote the same UUID.

## Setup

```sh
npm install github:tahuq/capat
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[OK] capat identifier=1 ULIDs use Crockford base32 and sort lexically by time
[WARN] capat identifier=2 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] capat identifier=3 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] capat identifier=4 the nil UUID (all zeros) often slips through validation
[OK] capat identifier=5 some systems store UUIDs with braces or without hyphens
[WARN] capat identifier=6 uppercase and lowercase hex forms denote the same UUID
[WARN] capat identifier=7 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

capat only handles version sort for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
