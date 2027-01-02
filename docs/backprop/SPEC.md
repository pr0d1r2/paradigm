# SPEC

## §G GOAL

page `docs/backprop/README.md` — stage 10: bug after green → §B row + the §V invariant that would have caught it; public defect record.

## §N NAV

rel|path|lens
up|.|-
up|docs|public pages: essay, prompt format, members page, language pages, ledgers; stage & topic pages in children
self|docs/backprop|page `docs/backprop/README.md`: bug after green → §B row + the §V invariant that would have caught it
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
sib|docs/propagation|page `docs/propagation/README.md`: a fleet-wide decision → issue in each affected repo & promoted into paradigm
sib|docs/guardrails-over-watching|page `docs/guardrails-over-watching/README.md`: nobody watches an agent work
sib|docs/spec-before-code|page `docs/spec-before-code/README.md`: intent, gap rounds & a checked spec come before the first line of code
sib|docs/parallel-agents|page `docs/parallel-agents/README.md`: parallel workers need isolation, budgets & cleanup, & what broke without them
sib|docs/unflattering-record|page `docs/unflattering-record/README.md`: the public defect record & numbers counted in the direction that costs
sib|docs/green-means-working|page `docs/green-means-working/README.md`: why a green gate means working code, & what green ⊥ proves

## §C CONSTRAINTS

- page shape & ledgers per parent `docs` §C.
- explains root invariants, each indexed by root §V & held here in full:
- `paradigm/V33`: bug found after green → §B row + the §V invariant that would have caught it (`ck:backprop`). public record in `docs/LLM-DISCLAIMER.md`, each naming its fix commit. ∵ bug w/o invariant recurs.
- `paradigm/V34`: ∀ count stated in prose (disclaimer, README, posts) generated, ⊥ typed; drift step fails when stale. ∵ a disclaimer's stated §V/§B counts drifted from its spec (D26).

## §I INTERFACES

- page: `docs/backprop/README.md`. anchors become public API once a post links them (D11).

## §T TASKS

id|status|task|cites
T1|x|draft page: claim, evidence from root §R & members, how-to, where next|-
T2|.|candidate (`paradigm/V6`): mechanical arms: tool does an agent step's mechanical share, LLM only what no check decides; repeated LLM decision → check (was root T22)|`paradigm/V6`,`paradigm/V33`
T3|.|candidate (`paradigm/V6`), owner 2027-01-02: fix order = requirement → test → fix: a commit fixing a bug changes the spec (§V \| §B) & a test, else names why in a trailer. widens `paradigm/V33` (bug after green) to ∀ fix ∵ code-only fix leaves spec wrong & class returns. checker: commit-msg step flags a fix w/o spec & test change \| reason. evidence: private fleet practice; ⊥ public member yet|`paradigm/V6`,`paradigm/V27`,`paradigm/V33`
