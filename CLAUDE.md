# OKF Skills

Claude Code plugin providing skills for authoring and maintaining **Open Knowledge Format** bundles.

## Overview

4 skills covering the lifecycle of a knowledge bundle: scaffold it (`okf-bundle`), write a concept in
it (`okf-concept`), keep it true (`okf-verify`), and gate it (`okf-quality`, which complements
`setup-git-hooks` the way `elixir-quality` does for Elixir).

This is a **format plugin**, in the family of `diataxis-skills`, `c4-skills` and `obsidian-skills` —
one artifact format, its conventions and its checks. It is not a lifecycle plugin; ADR-0008's
orchestration/maintenance taxonomy governs that other family and does not apply here.

## Provenance

The procedures were extracted from practice on two OKF bundles in the `SupplyChain` workspace
(`software-supply-chain-landscape`, 65 concepts, and `instruction-artifact-supply-chain`), after each
had been run by hand at least twice. Nothing here is speculative generalisation from the
specification — every rule in the skills exists because doing it the other way went wrong first.

Both bundles' conventions were, at the time of extraction, duplicated across two `CLAUDE.md` files
and edited in lockstep. That duplication is what the plugin replaces.

## Scope Boundary

**In**: the OKF format, concept authoring, attribution mechanics, expiry and re-verification, bundle
structure and versioning.

**Out**:

- **Conformance checking.** Delegated to [`okfcli/okf`](https://github.com/okfcli/okf), the
  vendor-neutral Go CLI. It covers §5.1/§5.2/§5.5/§8/§9 and links — more of the [spec](https://github.com/GoogleCloudPlatform/open-knowledge-format/blob/main/SPEC.md) than the local
  gates ever did, and it is maintained by people reading the spec. The skills add only the one
  residual check it does not perform: `verified` without `sources`. (Both footnote-*definition*
  directions were residual until `okf` v0.5.0 began reporting them.) Do not reimplement conformance here.
- **The local gate scripts.** Not here, and this file does not say where they live today — it
  said `supplychain-workspace/workspace/scripts` until 2026-09-14, a month after that stopped being
  true. The events: two of the original three were superseded by `okf validate` on 2026-08-03;
  `check-okf.py` was retired for `okf-gate` on 2026-08-10 (`supplychain-workspace` ADR-0010); and the
  format-generic checkers moved up to the outer workspace meta-project's `workspace/scripts` on
  2026-08-13, when `knowledge-workspace` was created. Ask the filesystem for the current set.
- **RAG and retrieval.** OKF is a knowledge *format*; how a corpus is chunked, embedded and served is
  a different concern (see the `ragu-*` projects). See `Skills/CLAUDE.md` on Skills vs OKF vs RAG.
- **Diátaxis.** An OKF concept is closest to Diátaxis reference/explanation, but the frameworks
  answer different questions and neither subsumes the other. `diataxis-skills` stays separate.

## Development Conventions

- Skills run in the *target bundle's* working directory
- **Validation sections are executable** — commands with expected output, exit 0/1, usable as a hook
  or CI step unmodified. Per ADR-0009: prefer a check that fails over a paragraph that instructs
- **Do not ship a control you have not run.** Every check in this plugin was executed against a real
  bundle, and the structural ones were negative-tested against a deliberately broken fixture. This
  is not ceremony: 0.1.0 shipped versioning guidance that violated OKF §9, and running `okf validate`
  is what caught it
- **Claims about what `okf` does or does not check must be re-measured, not remembered.** The
  coverage table in `okf-concept` is pinned to v0.5.0 (2026-10-27); upstream is active — it moved 0.2.1 → 0.5.0 in under three months and absorbed two of the three residual checks
- The `okf-quality` gates depend on `okf` and [`yq`](https://github.com/mikefarah/yq) and fail closed without them; two `okf-verify` scripts
  (the inventory and the pull-request check) still depend on `python3` + `pyyaml`. No plugin-local
  scripts to install
- Distinguish **spec** from **house convention** everywhere. OKF v0.2 requires parseable frontmatter
  and a non-empty `type`; almost everything else these skills recommend is a choice, and must be
  labelled as one
- SPDX license headers (MIT)
- `metadata.version` in every SKILL.md tracks `version` in `plugin.json` — bump in lockstep
- Installation: public marketplace `jrjsmrtn-skills` (ADR-0005); graduated 2026-08-05 per skills-workspace ADR-0012 as amended

## Known Limits

- **n=2 bundles, one author.** The `stale_after` tier table and the type vocabulary are worked
  examples from one subject domain, not defaults. They are presented that way in the skills and
  should stay that way until a third bundle in an unrelated domain tests them.
- **`okf_version` targets OKF v0.2.** The spec-versus-convention table in `okf-concept` is pinned to
  that revision and needs re-checking when it moves.

## Remotes

- origin: private git server
- github: `jrjsmrtn/okf-skills` — published 2026-08-05; ask the forge for its visibility, since this
  line said *private* for six weeks after it was not
