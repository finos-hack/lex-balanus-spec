# Lex Balanus Specification

The core specification behind [Lex Balanus](https://github.com/finos-hack/lex-balanus):
the StatuteDistill product requirements, the Rulebook Consolidation Instruction Set,
and the deterministic fixtures used to test the core calculus.

## Contents

| File | What it is |
|---|---|
| `statutedistill-prd-v0.2.md` | Product requirements: canonical schema, authority graph, transformation calculus, effect classes, review model |
| `rulebook-consolidation-instruction-set-v0.1.md`, `-v0.2.md` | The consolidation method, phase by phase, with human ratification points |
| `history/AGENTS-slice-one.md` | Historical: the build order for the first deterministic slice, written for a coding agent |
| `FIXTURE_NOTES.md` | What the fixtures contain and how their quotations are labelled |
| `as_built.json`, `intended.json`, `gold_findings.json`, `relate_offense_case.json`, `sources.json`, `authority_graph.json` | Fixtures for a D.C. theft reference case |
| `cross_regime_reporting.allium` | An illustrative worked example in Allium v3 (see `PROVENANCE.md`) |

## Versions

- **PRD v0.2** is the current draft. The Lex Balanus app's `spec/spec/00-core-calculus.md`
  takes its §§7–10 as the source of truth.
- **Instruction Set v0.1 and v0.2** are kept for the record. Both are superseded by
  v0.3, which is maintained in the Lex Balanus app repository as `spec/spec/30-instruction-set.md`.

## Fixtures

The fixtures cover a single reference case: theft under the D.C. Code and the Revised
Criminal Code. The as-built specification is the law as of 1 January 2020, the baseline
the Revised Criminal Code work analysed, not today's code. Unmarked quotations are short fragments of public-domain text.
`[FIXTURE]` marks a paraphrase. One authority is a labelled `[PLACEHOLDER]`, not a real
citation. `FIXTURE_NOTES.md` has the details.

## Licensing

- Written specifications and notes (Markdown): [CC BY 4.0](LICENSE-CC-BY-4.0.txt)
- JSON fixtures and the Allium example: [Apache License 2.0](LICENSE)

See [NOTICE](NOTICE).

## Contributing

Every commit needs a DCO sign-off (`git commit -s`). See [CONTRIBUTING.md](CONTRIBUTING.md).

## AI assistance

These documents and fixtures were drafted with AI assistance, under human direction and review.
