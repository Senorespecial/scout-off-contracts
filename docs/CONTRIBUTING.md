# Contributing

Thanks for contributing to ScoutChain Soroban contracts! Pull requests run the
checks described below; please also follow the project's
[Contributor Covenant](https://www.contributor-covenant.org/).

## Setup

```bash
rustup target add wasm32-unknown-unknown
rustup component add clippy rustfmt
cp .env.example .env
```

## Before opening a PR

```bash
cargo test --workspace          # all tests must pass
cargo clippy --workspace        # zero warnings
cargo fmt --all -- --check      # formatting must be clean
```

## Contract change checklist


## Cross-cutting change checklist

Apply **in addition to** the Contract change checklist above. Tick every item
that applies; for items that don't, delete the line with a note like
`N/A — only changed docs`.

- [ ] **Cross-contract changes** — Every dependent contract and integration
      test was updated (e.g. changing `progress.advance_level` requires a matching
      read in `verification` and a snapshot test); the change is atomic where
      the existing comment in the affected function claimed atomicity.
- [ ] **Event schema changes** — `docs/CONTRACT_REFERENCE.md` "Events" tables,
      `migrations/001_initial_schema.sql`, and the auto-regenerated TypeScript
      bindings from `./scripts/generate-bindings.sh` were updated to match the
      new event topics / data payload. Old events must remain backward-compatible.
- [ ] **Error code changes** — `docs/CONTRACT_REFERENCE.md` "Error Codes"
      tables and the inline error table near the top of `README.md` reflect any
      new / renumbered variants; downstream clients (frontend, indexer, SDK) have
      been notified in the PR description.
- [ ] **TTL constant changes** — `INSTANCE_TTL_*`, `PERSISTENT_TTL_*`,
      `TRIAL_TTL_*`, etc. were reviewed against the production ledger cadence
      (~5 s/ledger); bumping TTLs increases rent cost, lowering them risks
      data eviction. State the expected tier here: ________.
- [ ] **Storage key additions** — Any new `DataKey` variant was reviewed for
      collision potential against reserved symbol names and documented in the
      `DataKey` enum's doc comment (`contracts/<contract>/src/types.rs`).
- [ ] **Bindings regeneration** — Re-ran `./scripts/generate-bindings.sh [network]`
      after a public-contract API change (new/changed/renamed fn signature or
      `Vec<T>` → page-struct shape) **or** an event/error-code change, and
      committed the updated `bindings/{registration,verification,progress,scout_access}/`
      tree so the published TypeScript client cannot drift away from the on-chain WASM.
      Treat the regenerated `bindings/` tree as in-repo truth: do not hand-patch
      generated files; regenerate from source of truth.

- [ ] New functions have unit tests covering the happy path and at least one error case
- [ ] Any new `DataKey` variant is documented with a comment
- [ ] Cross-contract calls are documented with a comment explaining the atomicity guarantee
- [ ] `ai.md` is updated if shared types, events, or env vars changed
- [ ] `docs/CONTRACT_REFERENCE.md` is updated with new functions

## Pull-request checklist enforcement

The repository ships with a GitHub Actions workflow
(`.github/workflows/pr-checklist.yml`) that runs on every PR. It:

1. **Fails the check** if the PR body does not contain at least one
   `Closes #N` / `Fixes #N` reference. Both issues this PR closes must be
   referenced verbatim — the workflow uses PCRE with the pattern
   `\b(closes|fixes|resolves)\s+#[0-9]+\b` to detect GitHub's closing
   keywords.
2. Verifies that the PR body contains every required section from
   `.github/pull_request_template.md` (Contract change checklist,
   Cross-cutting change checklist, **Bindings regeneration**, Local
   validation, Issue reference) — `grep -Fq` will match a section header
   _or_ a checklist item, so ticking the bullet under
   `Cross-cutting change checklist` is sufficient.

To satisfy the workflow, make sure the PR description references the
issue(s) with one of the recognised GitHub closing keywords.

## Validator authorization changes

Changes to validator registration, revocation, or milestone approval logic require explicit
review from a second team member before merge — these are the trust anchors of the platform.
