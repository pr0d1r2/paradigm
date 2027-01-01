# SPEC

## §G GOAL

page `docs/guardrails/README.md` — stage 6: guardrails before product code, one check per commit, each proven against a planted violation.

## §N NAV

rel|path|lens
up|.|-
up|docs|public pages: essay, prompt format, members page, language pages, ledgers; stage & topic pages in children
self|docs/guardrails|page `docs/guardrails/README.md`: guardrails before product code, one check per commit, each proven against a planted violat
sib|docs/intent|page `docs/intent/README.md`: a human writes `SPEC-PROMPT.md`
sib|docs/gap-rounds|page `docs/gap-rounds/README.md`: an agent reads the prompt against the fleet & lists gaps
sib|docs/spec-run|page `docs/spec-run/README.md`: `ck:spec` turns the prompt into `SPEC.md`, one section \| node per commit
sib|docs/federation|page `docs/federation/README.md`: the spec splits into sherd nodes, one per directory, so a worker reads one node's chain, ⊥
sib|docs/waves|page `docs/waves/README.md`: `sherd` orders nodes into waves
sib|docs/reconciliation|page `docs/reconciliation/README.md`: every wave closes w/ spec reconciliation (interfaces match what workers built, invented ru
sib|docs/spec-rounds|page `docs/spec-rounds/README.md`: gap & `ck:check` drift rounds on the spec repeat until a round finds nothing
sib|docs/dev-shell|page `docs/dev-shell/README.md`: nix flake + direnv pin every tool
sib|docs/gate|page `docs/gate/README.md`: one `hk.pkl` on commit, push & CI
sib|docs/release|page `docs/release/README.md`: `cargo-release`, Keep a Changelog, version ladder
sib|docs/backprop|page `docs/backprop/README.md`: bug after green → §B row + the §V invariant that would have caught it
sib|docs/propagation|page `docs/propagation/README.md`: a fleet-wide decision → issue in each affected repo & promoted into paradigm
sib|docs/guardrails-over-watching|page `docs/guardrails-over-watching/README.md`: nobody watches an agent work
sib|docs/spec-before-code|page `docs/spec-before-code/README.md`: intent, gap rounds & a checked spec come before the first line of code
sib|docs/parallel-agents|page `docs/parallel-agents/README.md`: parallel workers need isolation, budgets & cleanup, & what broke without them
sib|docs/unflattering-record|page `docs/unflattering-record/README.md`: the public defect record & numbers counted in the direction that costs
sib|docs/green-means-working|page `docs/green-means-working/README.md`: why a green gate means working code, & what green ⊥ proves

## §C CONSTRAINTS

- page shape & ledgers per parent `docs` §C.
- explains root invariants, each indexed by root §V & held here in full:
- `paradigm/V21`: guardrails before product code: one check per commit; commit body shows planted violation rejected; hooks live from commit that brings hk. ∵ `.:R7`; guard never seen rejecting ≡ guard that cannot.
- `paradigm/V22`: gate running zero steps = failure: evaluated step count ! be > 0 & equal declared count. ∵ `.:R9`.

## §I INTERFACES

- page: `docs/guardrails/README.md`. anchors become public API once a post links them (D11).

## §T TASKS

id|status|task|cites
T1|x|draft page: claim, evidence from root §R & members, how-to, where next|-
T2|.|candidate (`paradigm/V6`), owner 2027-01-01 as principle: guarantee of a running system proven at run time, ⊥ inferred from config: probe in place, refuse to go on when probe fails; proof cached, key = ∀ input it depends on; probe proves only what it tests ∴ probe list part of spec & grows. ∵ setting silently ignored ≡ setting that works. checker: planted violation per probe, as `paradigm/V21`. widens `paradigm/V21`, `paradigm/V22` from gates to running systems|`paradigm/V6`,`paradigm/V21`,`paradigm/V22`
T3|.|candidate (`paradigm/V6`), proposed 2027-01-01, ⊥ owner yes: ∀ probe of T2 has a control: forbidden act shown to succeed w/o protection, else offline machine "proves" network isolation. may fold into T2|`paradigm/V6`,`paradigm/V21`
T4|.|candidate (`paradigm/V6`), owner 2027-01-01: not checked ≠ clean: crash, timeout, limit \| unsupported input → own visible result & blocks. widens `paradigm/V22` (gate w/ zero steps) to ∀ check|`paradigm/V6`,`paradigm/V22`
T5|.|candidate (`paradigm/V6`): hostile fixtures generated, ⊥ stored: seeded generator in git, ⊥ its output ∵ stored samples can get repo flagged & steer agents reading it. owner 2027-01-01 for 1 private member; fleet rule proposed, ⊥ owner yes|`paradigm/V6`,`paradigm/V21`
T6|.|evidence for `paradigm/T27`: 2027-01-01 a private intent session reached the same rule unprompted (∀ law has a test failing when law broken). ⊥ shipped ∴ T27 stays candidate; move into root T27 row at next root ceiling raise|`paradigm/T27`,`paradigm/V6`
T7|.|characterization stage for inherited code (forks, legacy), between guardrails & first wave (paradigm#22): tests only, ⊥ source change; uncovered lines inventoried (a) testable now (b) after refactor (c) untestable in CI; exclusion cap beside floor, floor only rises, cap only falls; `paradigm/V13` entry criterion for inherited code; trailer value TBD. evidence: age-plugin-se PRs #12, #14 to #19 (2026-10-18; docs/waves, docs/gate). wording = owner's; ⊥ invariant until decided (was root T16)|`paradigm/V13`,`paradigm/V18`,`paradigm/V24`,`paradigm/V25`,`paradigm/V36`
