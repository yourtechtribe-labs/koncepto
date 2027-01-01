# koncepto

> A semantic concept graph for codebases: what your code **means**, not just what it does. Check it before and after you edit, from the terminal, CI or a coding agent.

[![Status](https://img.shields.io/badge/status-pre--alpha-orange)]() [![License](https://img.shields.io/badge/license-MIT-blue)]() [![npm](https://img.shields.io/npm/v/@yourtechtribe-labs/koncept-cli/alpha)](https://www.npmjs.com/package/@yourtechtribe-labs/koncept-cli)

<img src="./docs/demo.svg" width="640" alt="Animated terminal demo: before an agent edits src/refunds.ts, 'koncepto affected' warns that code booking a ledger entry must also clear the balance cache. The edit drops that line and 'koncepto check' fails; the line goes back and it passes.">

<img src="./docs/demo.svg" width="640" alt="Animated terminal demo: before an agent edits src/refunds.ts, 'koncepto affected' warns that code booking a ledger entry must also clear the balance cache. The edit drops that line and 'koncepto check' fails; the line goes back and it passes.">

## What

Code graphs (Aider repomap, GitNexus, Sourcegraph) capture **structural** relations: who imports who, who calls who. They miss **semantic** invariants, the cross-cutting rules that live in code not related by imports:

- "Fix B" lives in 7 files but isn't a function or a class
- "All UI counting workload must exclude manual-override participants"
- "Sector value strings must match `SectorAssignment.sector` keys exactly"

`koncepto` is the curated semantic layer: concepts in YAML, versioned with your code, queried and enforced by a CLI.

## Quickstart

```bash
# Install in your project
pnpm add -D @yourtechtribe-labs/koncept-cli@alpha

# Bootstrap
npx koncepto init

# Write a concept (YAML)
$EDITOR .koncept/concepts/my-concept.yaml

# Validate the registry and run the static checks
npx koncepto verify

# Before editing: which concepts and invariants does this change touch?
npx koncepto affected --files=src/billing/cache.ts
```

Without installing: `npx -y @yourtechtribe-labs/koncept-cli@alpha <command>`. There is no unscoped `koncepto` package on npm.

## Commands

| Command | What it does |
|---|---|
| `init` | Creates `.koncept/` |
| `verify` | Validates every concept, runs the static checks, writes the index |
| `list`, `link` | Browse the registry, add a file to a concept |
| `affected` | Concepts and invariants touched by a diff; `--for-task` keeps only those that apply to a task (LLM judge) |
| `check` | Runs the executable check of each invariant |
| `review` | LLM review of the invariants that have no executable check |
| `lint-naming` | Flags new uses of a naming alias a concept forbids (LLM judge) |

The judge used by `--for-task`, `review` and `lint-naming` is the Anthropic API (`ANTHROPIC_API_KEY`) or your Claude Code plan (`--judge claude-code`). Details in the [CLI README](./packages/koncept-cli/README.md).

## Enforced invariants

An invariant is **advisory** by default: `affected` surfaces it, but nothing evaluates it. Give it a `check` and it becomes an **enforced gate** that `koncepto verify` fails on:

```yaml
invariants:
  - id: invalidate-projection-cache
    description: A standalone sync that invalidates the banking cache must also
      invalidate the projection cache, or the /cashflow opening balance goes stale.
    severity: high
    check:
      kind: implication        # per participant file: if it matches `if`, it must also match `then`
      over: { role: writer }
      if: "BankingCacheService"
      then: "CacheInvalidationService|on_full_sync"
```

Static kinds (`implication`, `symbol_present`, `forbidden`, `grep`) run on `koncepto verify` by default (fast, read-only; `--no-checks` to skip). The shell escape hatch (`kind: command`) runs only on `koncepto check`.

## Status

**Pre-alpha.** Schema and command surface may break before `0.1.0` final. See the [roadmap](./ROADMAP.md). The repo uses koncepto on itself: see [.koncept/concepts/](./.koncept/concepts/); `pnpm dogfood` runs `koncepto verify` against it.

The MCP server that shipped up to `0.2.0-alpha.10` (`koncept-mcp-server`) is retired: the CLI does more, works the same in CI and needs no server registration.

## Architecture

Two packages in a pnpm workspace:

- `@yourtechtribe-labs/koncept-core`: Zod schema, YAML parser, indexer, checks
- `@yourtechtribe-labs/koncept-cli`: the `koncepto` command

## License

MIT, see [LICENSE](./LICENSE).
