# ramub

ramub is a small TypeScript tool for array shape on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

ramub: compact json utility for array shape (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/ramub/releases)
- [Wiki](https://github.com/fehoz/ramub/wiki)

## Why

The tool exists because a UTF-8 byte order mark before the first brace breaks many strict parsers. A related trap is that duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Usage

```sh
npx ramub input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/ramub
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
ramub: document 1: fix - a UTF-8 byte order mark before the first brace breaks many s
ramub: document 2: warn - duplicate object keys are legal per RFC 8259 but most parser
ramub: document 3: fix - deeply nested arrays can exhaust a recursive parser's stack
ramub: document 4: fix - NaN and Infinity are not valid JSON even though JavaScript c
ramub: document 5: ok - key order is not significant, so canonical output needs an e
ramub: document 6: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
ramub: document 7: fix - a UTF-8 byte order mark before the first brace breaks many s
ramub: document 8: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.
