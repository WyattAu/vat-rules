# AGENTS.md - vat-rules

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->

Generated 2026-12-28 from engineering-standards/estate.yml.

**What this is**: The tax vocabulary both sides of a ledger share: UNCL5305 categories with their CEF VATEX-* reasons, UNTDID 1001 document types, ZATCA's five issue reasons, the four rounding regimes, and TieMode. Zero dependencies by design; TieMode is policy vocabulary, not arithmetic machinery, so a table of tax codes does not depend on a double-entry engine to say round-ties-away-from-zero. Extracted 2026-10-06 so AP imports the same table AR does.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `vat-rules` |
| site | <https://vat-rules.wyattau.com/> |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Contract and usage | `README.md` |
| Pattern adoption record | `PATTERN_ADOPTION.md` |
| Crate manifest | `Cargo.toml` |
| Vocabulary implementation | `src/lib.rs` |
| Tax calculations | `src/tax.rs` |
