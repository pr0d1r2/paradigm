# SPEC

## §G GOAL

page `docs/green-means-working/README.md` — topic: why a green gate means working code, & what green ⊥ proves.

## §N NAV

rel|path|lens
up|.|-
up|docs|public pages: essay, prompt format, members page, language pages, ledgers; stage & topic pages in children
self|docs/green-means-working|page `docs/green-means-working/README.md`: why a green gate means working code, & what green ⊥ proves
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
sib|docs/propagation|page `docs/propagation/README.md`: a fleet-wide decision → issue in each affected repo & promoted into paradigm
sib|docs/guardrails-over-watching|page `docs/guardrails-over-watching/README.md`: nobody watches an agent work
sib|docs/spec-before-code|page `docs/spec-before-code/README.md`: intent, gap rounds & a checked spec come before the first line of code
sib|docs/parallel-agents|page `docs/parallel-agents/README.md`: parallel workers need isolation, budgets & cleanup, & what broke without them
sib|docs/unflattering-record|page `docs/unflattering-record/README.md`: the public defect record & numbers counted in the direction that costs

## §C CONSTRAINTS

- page shape & ledgers per parent `docs` §C.
- explains root invariants `paradigm/V45`, `paradigm/V46`, `paradigm/V24`, `paradigm/V25`, `paradigm/V22`, `paradigm/V23`, `paradigm/V31`; names candidates `paradigm/T25`, `paradigm/T26`, `paradigm/T28` as ⊥ checked yet.
- ∀ way green lies names the check refusing it | says none exists yet. evidence = public fleet only (`paradigm/V37`); ⊥ cite outside posts | people.

## §I INTERFACES

- page: `docs/green-means-working/README.md`. anchors become public API once a post links them (D11).

## §T TASKS

id|status|task|cites
T1|x|draft page: ways green lies & check refusing each, what green ⊥ proves yet, evidence, how-to|-
T2|.|candidate (`paradigm/V6`), proposed 2027-01-01, ⊥ owner yes: 2nd backend inherits tests, ⊥ code: guarantees written as behaviour-only checks; new backend done when it passes same list. related `paradigm/T24`|`paradigm/V6`,`paradigm/T24`
T3|.|candidate (`paradigm/V6`), proposed 2027-01-01, ⊥ owner yes: watcher shows it is alive: anything reporting only problems also reports it runs, else its failure reads as good news. widens `paradigm/V22` from gate to long-running watcher|`paradigm/V6`,`paradigm/V22`
T4|.|evidence for `paradigm/T28`: 2027-01-01 a private intent session reached the same rule unprompted (branch ⊥ changes check judging it). ⊥ shipped ∴ T28 stays candidate; move into root T28 row at next root ceiling raise|`paradigm/T28`,`paradigm/V6`
