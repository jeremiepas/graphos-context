# graphos-context

[![ci](https://github.com/jeremiepas/graphos-context/actions/workflows/ci.yml/badge.svg)](https://github.com/jeremiepas/graphos-context/actions/workflows/ci.yml)

LLM context-graph selection and token-budgeted formatting.

Pick the part of a code knowledge graph that answers a question and render
it for a language-model prompt: seed matching, bounded neighbourhood
expansion, community-aware ranking, recency boosts for conversation nodes,
noise filtering, and formatting under a token budget. Operates on
[graphos-types](https://github.com/jeremiepas/graphos-types) graphs.
Extracted from [Graphos](https://github.com/jeremiepas/Graphos).

## Modules

| Module | Contents |
| --- | --- |
| `Graphos.Context` | `QueryComplexity`, `ContextBudget`, `SelectedContext`, `SelectionStrategy`, `ConversationNode`, `ConversationRelation`, `defaultBudget`, `budgetForComplexity`, `emptySelectedContext` |
| `Graphos.Context.Select` | `selectContext`, `selectContextBounded`, `classifyComplexity`, `computeBudget` and the selection strategies |
| `Graphos.Context.Format` | `formatContextForLLM`, `formatContextForLLMBudgeted`, `countContextTokens` |
| `Graphos.Context.Temporal` | recency boost of timestamped nodes |
| `Graphos.Context.TemporalConfig` | `TemporalConfig`, `HistoryBoostConfig` and their validation |

## Example

```haskell
import Graphos.Context (QueryComplexity(..), budgetForComplexity)

main :: IO ()
main = print (budgetForComplexity CrossModule 4000)
```

## Using it

The package is not on Hackage yet. Depend on it from a `cabal.project`:

```cabal
source-repository-package
  type: git
  location: https://github.com/jeremiepas/graphos-context.git
  tag: <commit or tag>
```

and add `graphos-context` to your `build-depends`.

## Development

The dev shell is [devenv](https://devenv.sh) (GHC 9.10, cabal, HLS,
hspec-discover), the same toolchain as Graphos:

```console
devenv shell -- bash -c 'cabal build all --flag dev && cabal test all --flag dev'
```

`--flag dev` turns warnings into errors.

Until the packages are on Hackage, this repository's `cabal.project`
fetches `graphos-types` from GitHub with a
`source-repository-package` stanza pinned to a commit, so a fresh clone
builds on its own.

## Continuous integration

`.github/workflows/ci.yml` builds and tests every push and pull request on a
GitHub-hosted Ubuntu runner, with the toolchain from `devenv.nix`. Actions are
pinned to commit SHAs and the workflow token is read-only.

## Releasing to Hackage

Releases are manual; no workflow uploads anything. To publish a version:

1. Bump `version:` in `graphos-context.cabal` and add a `CHANGELOG.md` entry.
2. For a package that depends on other `graphos-*` packages, publish those
   first and drop the `source-repository-package` stanzas from
   `cabal.project`.
3. `cabal check && cabal sdist`
4. `cabal upload dist-newstyle/sdist/graphos-context-<version>.tar.gz` (candidate),
   check the candidate page, then `cabal upload --publish ...`.
5. `cabal haddock --haddock-for-hackage && cabal upload --documentation --publish dist-newstyle/graphos-context-<version>-docs.tar.gz`
6. Tag the commit `v<version>` and push the tag.

Uploading needs the maintainer's Hackage credentials (`~/.config/cabal/config`
or `--token`); none are stored in this repository.

## License

MIT, see [LICENSE](LICENSE).
