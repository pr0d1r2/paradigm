# SPEC

## §G GOAL

page `docs/gap-rounds/README.md` — stage 2: an agent reads the prompt against the fleet & lists gaps; the human answers in numbered, dated decision rounds.

## §N NAV

rel|path|lens
up|.|-
up|docs|public pages: essay, prompt format, members page, language pages, ledgers; stage & topic pages in children
self|docs/gap-rounds|page `docs/gap-rounds/README.md`: an agent reads the prompt against the fleet & lists gaps
sib|docs/intent|page `docs/intent/README.md`: a human writes `SPEC-PROMPT.md`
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
sib|docs/green-means-working|page `docs/green-means-working/README.md`: why a green gate means working code, & what green ⊥ proves

## §C CONSTRAINTS

- page shape & ledgers per parent `docs` §C.
- explains root invariants, each indexed by root §V & held here in full:
- `paradigm/V5`: gap answers append as new dated round of numbered decisions. earlier decision edited only to ALIGN & names the amending decision. ⊥ silent reversal, ⊥ renumber. ∵ decisions cited by number from commits, specs & pages.
- `paradigm/V6`: ∀ decision tagged local | candidate. candidate promoted into paradigm after member ships, ⊥ before. ∵ unshipped rule = guess.

## §I INTERFACES

- page: `docs/gap-rounds/README.md`. anchors become public API once a post links them (D11).

## §T TASKS

id|status|task|cites
T1|x|draft page: claim, evidence from root §R & members, how-to, where next|-
T2|.|candidate (`paradigm/V6`): a gap answered by a choice elaborates options first: ≥2 rows incl. build & ∀ buy \| adopt candidate; per row fit vs §G & §C, terms quoted from source & dated (licence, price, limits, lock-in), reversibility, falsifying probe = cheapest check that kills it; decision cites its rows; ⊥ trial \| setup before probe passes; assess open licence, lock-in, testability, reproducible build; adopted pick sits behind a replaceable interface; rejected rows stay w/ reason ∴ ⊥ evaluated twice (owner 2027-01-02 merged a private candidate here). pilots: `sherd` T3, then T2 of `docs/federation`'s tool choice|`paradigm/V5`,`paradigm/V6`
T3|.|candidate (`paradigm/V6`), proposed 2027-01-01, ⊥ owner yes: packaging = review pass: writing a handoff exposes gaps ∴ package, list gaps, bump version. evidence: 2027-01-01 first bundle of a private tool family exposed 3 gaps discussion missed. may land as note on `paradigm/V5` \| `paradigm/V10`, ⊥ own rule|`paradigm/V5`,`paradigm/V6`,`paradigm/V10`
