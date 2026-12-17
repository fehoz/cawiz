# cawiz

cawiz is a small TypeScript tool for crc fix on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

cawiz: compact hash utility for crc fix (typescript)


## Links

- [Releases](https://github.com/fehoz/cawiz/releases) and [wiki](https://github.com/fehoz/cawiz/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: base64 and base64url encodings differ in two characters and padding, and truncated digests are common in UIs but weaker.

## Usage

```sh
npx cawiz input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/cawiz
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
cawiz: digest 1: fix - base64 and base64url encodings differ in two characters and 
cawiz: digest 2: ok - truncated digests are common in UIs but weaker
cawiz: digest 3: warn - hex digests may be upper or lower case for the same value
cawiz: digest 4: warn - the same file hashed in text mode on Windows can differ
cawiz: digest 5: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

cawiz only handles crc fix for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
