# qigif-doc-sort-tool

qigif-doc-sort-tool is a TypeScript utility that inspects YAML documents for doc sort issues and returns a precise exit code.

qigif-doc-sort-tool - doc sort for YAML documents, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about doc sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/qigif-doc-sort-tool/releases) and [wiki](https://github.com/gomyx/qigif-doc-sort-tool/wiki)

## Getting it

```sh
npm install github:gomyx/qigif-doc-sort-tool
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qigif-doc-sort-tool sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---.

## Sample output

```
qigif-doc-sort-tool [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
qigif-doc-sort-tool [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
qigif-doc-sort-tool [pass] document #3: anchors and aliases can expand exponentially (the billion la
qigif-doc-sort-tool [note] document #4: tabs are not allowed for indentation, only spaces
qigif-doc-sort-tool [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
qigif-doc-sort-tool [pass] document #6: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
