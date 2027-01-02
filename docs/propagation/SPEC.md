# SPEC

## §G GOAL

page `docs/propagation/README.md` — stage 11: a fleet-wide decision → issue in each affected repo & promoted into paradigm.

## §N NAV

rel|path|lens
up|.|-
up|docs|public pages: essay, prompt format, members page, language pages, ledgers; stage & topic pages in children
self|docs/propagation|page `docs/propagation/README.md`: a fleet-wide decision → issue in each affected repo & promoted into paradigm
sib|docs/intent|page `docs/intent/README.md`: a human writes `SPEC-PROMPT.md`
sib|docs/gap-rounds|page `docs/gap-rounds/README.md`: an agent reads the prompt against the fleet & lists gaps
sib|docs/spec-run|page `docs/spec-run/README.md`: `ck:spec` turns the prompt into `SPEC.md`, one section \| node per commit
sib|docs/federation|page `docs/federation/README.md`: the spec splits into sherd nodes, one per directory, so a worker reads one node's chain, ⊥
sib|docs/waves|page `docs/waves/README.md`: `sherd` orders nodes into waves
sib|docs/reconciliation|page `docs/reconciliation/README.md`: every wave closes w/ spec reconciliation (interfaces match what workers built, invented ru
sib|docs/spec-rounds|page `docs/spec-rounds/README.md`: gap & `ck:check` drift rounds on the spec repeat until a round finds nothing
sib|docs/dev-shell|page `docs/dev-shell/README.md`: nix flake + direnv pin every tool
sib|docs/guardrails|page `docs/guardrails/README.md`: guardrails before product code, one check per commit, each proven against a planted violat
sib|docs/gate|page `docs/gate/README.md`: one `hk.pkl` on commit, push & CI
sib|docs/release|page `docs/release/README.md`: `cargo-release`, Keep a Changelog, version ladder
sib|docs/backprop|page `docs/backprop/README.md`: bug after green → §B row + the §V invariant that would have caught it
sib|docs/guardrails-over-watching|page `docs/guardrails-over-watching/README.md`: nobody watches an agent work
sib|docs/spec-before-code|page `docs/spec-before-code/README.md`: intent, gap rounds & a checked spec come before the first line of code
sib|docs/parallel-agents|page `docs/parallel-agents/README.md`: parallel workers need isolation, budgets & cleanup, & what broke without them
sib|docs/unflattering-record|page `docs/unflattering-record/README.md`: the public defect record & numbers counted in the direction that costs
sib|docs/green-means-working|page `docs/green-means-working/README.md`: why a green gate means working code, & what green ⊥ proves

## §C CONSTRAINTS

- page shape & ledgers per parent `docs` §C.
- explains root invariants, each indexed by root §V & held here in full:
- `paradigm/V35`: decision found fleet-wide → issue in ∀ affected repo & promoted into paradigm. ∵ copies in member prompts drift.
- `paradigm/V42`: shared convention values (edition & MSRV, clippy deny list & thresholds, rustfmt, workspace w/ `dev/` crate, flake inputs & cachix, hk fast/all split, commit-msg format, changelog check, size limits, ASCII-only, cargo-deny, `rust-mirror` test layout, `unsafe` forbid) read from public members' files, ⊥ typed here; each gets own invariant once pulled. private prompts only unnamed cross-check; disagreement → gap-round question. ∵ D43.

## §I INTERFACES

- page: `docs/propagation/README.md`. anchors become public API once a post links them (D11).

## §T TASKS

id|status|task|cites
T1|x|draft page: claim, evidence from root §R & members, how-to, where next|-
T2|.|candidate (`paradigm/V6`), owner 2027-01-02: upstream change proven at home first: report (unless reported) → small patch file on a pinned version, applied by the nix derivation → run for real w/ a test failing w/o it & before/after numbers → send upstream in the project's style w/ reason, numbers, runtime & what ⊥ tested → carry until the pin moves to a release that has it & the test still passes w/o the patch, then delete → fork only if upstream abandoned \| declines. reason ! security \| measured gain \| bug w/ test; taste ⊥ reason. 1 change per patch; each states why, upstream link, removal condition, & fixed-in release once upstream ships (checker input, offline). security flaw reported privately first; its patch, test & metadata stay out of public trees & public upstream until disclosure: upstream fixed release \| published advisory \| agreed date, whichever first. sending ! owner approval (cf. `paradigm/V32`). checker: flags a patch w/o reason, link \| removal condition, & one whose fixed-in release ≤ the pinned version. evidence: age-plugin-se fork fixed upstream warnings in tree (`docs/SWIFT.md`); patch-to-merge worked example ⊥ yet|`paradigm/V6`,`paradigm/V32`
