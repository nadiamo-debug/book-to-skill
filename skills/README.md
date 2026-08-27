# Brand Building Skills (vendored subset)

This directory bundles a subset of the [Brand Building Skills](https://github.com/arnabbagxd/brand-building-skills)
plugin by [Arnab Bag](https://github.com/arnabbagxd), MIT-licensed (see `LICENSE`).

It is unrelated to `book-to-skill`'s own extractor/generator pipeline (see
`AGENTS.md` and `docs/architecture.md` at the repo root) — these are
pre-authored, standalone skills, not output of the book-to-skill converter.
They are vendored here as an installable plugin (`.claude-plugin/marketplace.json`
at the repo root) for convenience.

## Scope

Only the skills that ship an `evals/` directory in the upstream repo were
imported, plus `brand-context`, which every one of them reads first and is
therefore a hard dependency rather than an optional extra:

| Skill | Has evals | Depends on |
|---|---|---|
| `brand-context` | no (foundation skill, no eval suite upstream) | — |
| `brand-strategy` | yes | `brand-context` |
| `brand-positioning` | yes | `brand-context` |
| `brand-audit` | yes | `brand-context` |
| `brand-naming` | yes | `brand-context` |

The upstream repo ships ~29 skills in total (brand-voice, brand-identity,
rebranding, meta-ads, email-marketing, etc.). Those were intentionally left
out of this import; pull the full upstream repo directly if you need them.

## Updating

These files are a point-in-time copy, not a git subtree/submodule. To pick
up upstream changes, re-copy the relevant `skills/<name>/` directories from
the upstream repo and re-check `CONTRIBUTING.md` there for any structural
changes to `SKILL.md` frontmatter or the `evals/evals.json` format.
