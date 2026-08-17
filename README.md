# arxiv

A small TypeScript client for the [arXiv API](https://info.arxiv.org/help/api/user-manual.html) (the Atom `rfc4287`-based query API).

## Install

```sh
pnpm install
```

## Build

```sh
pnpm build
```

Compiles `src/` to `dist/` via `tsc` (see `tsconfig.json`).

## Usage

```ts
import { ArxivClientGet, ArxivQuery } from "arxiv";

const query: ArxivQuery = {
  search_query: "au:del_maestro",
  max_results: 10,
};

const results = await ArxivClientGet(query);
```

`ArxivQuery` is validated with the `ArxivQuerySchema` zod schema in `src/Query.ts` and supports `search_query`, `id_list`, `start`, and `max_results`.

`search_query_prefixs` (`src/SearchQuery.ts`) lists the arXiv field prefixes (`ti`, `au`, `abs`, `co`, `jr`, `cat`, `rn`, `id`, `all`) used to build `search_query` strings.

## Test

```sh
pnpm test
```

Runs the Jest suite (`*.spec.ts`) via `ts-jest`.

## Lint

```sh
pnpm lint
```
