<!--
Mirror of docs/CONTRIBUTING.md "Contract change checklist" + "Cross-cutting
change checklist". The .github/workflows/pr-checklist.yml workflow also
requires that the PR body contain a `Closes #N` reference — keep the line at
the bottom of this template.
-->

## Summary

<!-- 1–3 sentences describing what this PR changes and why. -->

## Contract change checklist

- [ ] New functions have unit tests covering the happy path and at least one error case
- [ ] Any new `DataKey` variant is documented with a comment
- [ ] Cross-contract calls are documented with a comment explaining the atomicity guarantee
- [ ] `ai.md` is updated if shared types, events, or env vars changed
- [ ] `docs/CONTRACT_REFERENCE.md` is updated with new functions

## Cross-cutting change checklist

Apply **in addition to** the Contract change checklist above. Tick every
item that applies; for items that don't, delete the line with a note like
`N/A — only changed docs`.

- [ ] **Cross-contract changes** — every dependent contract and integration test was updated
- [ ] **Event schema changes** — `CONTRACT_REFERENCE.md` events tables, `migrations/001_initial_schema.sql`, and TypeScript bindings from `scripts/generate-bindings.sh` are in sync
- [ ] **Error code changes** — `CONTRACT_REFERENCE.md` error codes table and `README.md` error tables reflect any new / renumbered variants
- [ ] **TTL constant changes** — `INSTANCE_TTL_*` / `PERSISTENT_TTL_*` / `TRIAL_TTL_*` reviewed against production ledger cadence
- [ ] **Storage key additions** — any new `DataKey` variant reviewed for collision and documented in the enum's doc comment
- [ ] **Bindings regeneration** — re-ran `./scripts/generate-bindings.sh [network]` after any contract-API / event / error-code change and committed the updated `bindings/{registration,verification,progress,scout_access}/` tree; treat the regenerated `bindings/` tree as in-repo truth (do not hand-patch generated files)

## Local validation

```bash
cargo test --workspace
cargo clippy --workspace -- -D warnings
cargo fmt --all -- --check
bash scripts/check-docs.sh
```

## Issue reference

<!-- Required by .github/workflows/pr-checklist.yml — do not remove. -->

Closes #
