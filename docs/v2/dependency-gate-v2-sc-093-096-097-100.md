# Dependency Gate — V2-SC-093, V2-SC-096, V2-SC-097, V2-SC-100

Investigation record for issues #481, #482, #483 and #486. No production Solidity,
tests or fixtures are proposed here: all four are blocked on dependencies that are
not on `main`, and each issue body states the gate explicitly.

> This issue must remain unassigned until every dependency is verified complete
> and compatible.

This document records what was verified, so the gate can be re-checked cheaply
once the upstream work lands.

## Scope Under Investigation

| Issue | ID | Objective | Declared dependencies |
|---|---|---|---|
| #481 | V2-SC-093 | Cross-module authorization invariant harness | V2-SC-090, V2-SC-091 |
| #482 | V2-SC-096 | Reward allocation rounding and dust ownership | V2-SC-090, V2-SC-091 |
| #483 | V2-SC-097 | Slashing cannot exceed locked principal | V2-SC-090, V2-SC-091 |
| #486 | V2-SC-100 | Canonical rounding and precision library | V2-SC-090, V2-SC-091 |

All four declare the same two dependencies.

## Dependency Status

Verified at `main` = `58e1302` (`Merge pull request #545`).

| Dependency | Tracking issue | State | Assignee | Deliverable on `main`? |
|---|---|---|---|---|
| V2-SC-090 — V2 Contract Release Candidate Security Audit | #472 | **open** | `Abdulrasaq1515` | No. In flight as PR #588. |
| V2-SC-091 — Protocol-Wide Asset Conservation Invariant | #477 | **open** | `Babigdk` | No. In flight as PR #557 (open, mergeable, 5 files). |

Neither dependency is satisfied. Both are assigned to other contributors, and
neither has merged.

### Evidence that the deliverables are absent from `main`

- No asset-conservation invariant exists. A case-insensitive search for
  `asset conservation` / `assetConservation` across `contracts/`, `test/` and
  `docs/` returns nothing.
- No canonical rounding or precision library exists under `contracts/`. The only
  matches for `round` are `VerificationRoundManager`, `AppealVerificationRound`,
  `FrozenRoundConfigStore` and their interfaces — round *lifecycle*, unrelated to
  rounding arithmetic.
- `test/invariant/` does hold an established harness pattern to build on
  (`SlashingInvariant.t.sol`, `TimingInvariant.t.sol`, `FeeManagerInvariant.t.sol`,
  and six others), so the eventual work has a clear shape. What is missing is the
  formalized invariant those harnesses would assert against.

## Why This Blocks Rather Than Merely Complicates

Three of the four issues (#481, #482, #483) are *proof* tasks. Their deliverable is
a demonstration that a property holds. Without V2-SC-091's formalization on `main`,
there is no authoritative statement of the asset-conservation property to prove
against, so any harness written now would be asserting a property this PR invented
rather than the protocol's canonical one.

That is not a hypothetical collision. PR #557 by `Babigdk` — the assignee of #477 —
is open and mergeable and defines exactly that formalization. Writing a second,
independent version here would duplicate their assigned work and conflict with it
on merge.

The same applies to #486. A canonical rounding library is foundational and could in
principle be written without the conservation invariant, but PR #560 by
`npmInstallRegret` (`feat: specify aggregation tie, quorum, and rounding semantics`)
is open and already specifies rounding semantics for aggregation. Landing a
competing canonical library before that settles would fork the very semantics
#486 is meant to centralize.

## Secondary Constraint: Acceptance Bar Cannot Be Met Locally

Independently of the dependency gate, every one of the four issues requires:

> Full Foundry build, unit, fuzz, invariant, gas, lint, and configured
> static-analysis suites.

The repository is 145 contract files (~29,800 lines) and 45 test files (~10,900
lines), and `foundry.toml` sets `via_ir = true` with `optimizer_runs = 200`. The
`lib/forge-std` and `lib/openzeppelin-contracts` submodules are unpopulated in a
fresh clone. Satisfying that criterion needs a full Foundry toolchain, initialized
submodules, and a via-IR build of the whole tree — so evidence for the acceptance
criteria has to come from CI (`ci.yml`, `fuzz-tests.yml`, `gas-check.yml`) rather
than from a local run.

This is a note on where evidence must come from, not a reason the work cannot be
done.

## Missing Information

1. Merge order and target for PR #557 (V2-SC-091). The conservation invariant's
   final shape determines the harness interface for #481, #482 and #483.
2. Whether #486 (V2-SC-100) is expected to subsume, extend, or stay independent of
   the rounding semantics in PR #560. As written, both centralize rounding rules.
3. Whether V2-SC-090 (#472) must be *fully* merged, or whether its audit findings
   only need to be known. The audit is a report rather than code, so "complete and
   compatible" is ambiguous for a dependent code change.
4. The authoritative decimal set for #482's "all supported decimals". No
   `SUPPORTED_DECIMALS`-style constant was found under `contracts/`.

## Recommended Next Steps

1. Land PR #557 (V2-SC-091), then re-verify this gate. That single merge unblocks
   the proof interface for #481, #482 and #483.
2. Resolve the #486 / PR #560 overlap before starting #486 — a maintainer decision,
   not an implementation one. #486 is also the declared dependency of V2-SC-103,
   V2-SC-104, V2-SC-106 and V2-SC-109, so it gates a second batch behind it.
3. Sequence the four as #486 → #482 → #483 → #481. #482's dust and rounding
   assertions consume #486's library; #481's cross-module harness is broadest and
   benefits from the other three being settled first.
4. Keep each as its own PR at implementation time. Every issue body requires an
   independently reviewable change and prohibits automatic merge, so a combined
   change would not be reviewable against the stated criteria.

## Residual Risk If Merged As-Is

None to protocol behaviour: this document adds no executable code, no interfaces,
no storage and no deployment artifacts. The risk is purely informational — if the
dependency PRs land in a materially different shape, the sequencing advice above
needs re-checking against their merged form rather than their current diffs.
