# SPEC

## §G GOAL

page `docs/parallel-agents/README.md` — topic: parallel workers need isolation, budgets & cleanup, & what broke without them.

## §N NAV

rel|path|lens
up|.|-
up|docs|public pages: essay, prompt format, members page, language pages, ledgers; stage & topic pages in children
self|docs/parallel-agents|page `docs/parallel-agents/README.md`: parallel workers need isolation, budgets & cleanup, & what broke without them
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
sib|docs/unflattering-record|page `docs/unflattering-record/README.md`: the public defect record & numbers counted in the direction that costs
sib|docs/green-means-working|page `docs/green-means-working/README.md`: why a green gate means working code, & what green ⊥ proves

## §C CONSTRAINTS

- page shape & ledgers per parent `docs` §C.
- explains root invariants `paradigm/V14`, `paradigm/V15`, `paradigm/V16`, `paradigm/V17`.

## §I INTERFACES

- page: `docs/parallel-agents/README.md`. anchors become public API once a post links them (D11).

## §T TASKS

id|status|task|cites
T1|x|draft page: claim, evidence from root §R & members, how-to, where next|-
T2|.|candidate (`paradigm/V6`), proposed 2027-01-01, ⊥ owner yes: limits travel w/ work: budget passes w/ work between tools; limit restarting at each handover ⊥ limit|`paradigm/V6`,`paradigm/V17`
T3|.|candidate (`paradigm/V6`), proposed 2027-01-01, ⊥ owner yes: count work, ⊥ time: limits in bytes \| items ∴ same result ∀ machine; time = last resort; timed-out result ⊥ cached|`paradigm/V6`,`paradigm/V17`
T4|.|candidate (`paradigm/V6`), proposed 2027-01-01, ⊥ owner yes: 1 intent → several linked repos ∴ workspace = plain folder (⊥ git repo) of sibling repos; handoff beside them, ⊥ inside any. 1 lead session owns order & cross-repo interfaces; 1 sub-agent per repo, starting ⊥ agents. issue starts only after lead checks its deps' acceptance line, ⊥ on a sub-agent's word; shared interface changes only via lead, who tells ∀ affected sub-agent. parallel layers multiply (agents × gate steps × build threads) ∴ limit per layer (≤4 agents, 1 heavy cmd per agent, 2 per machine FIFO, 2 gate steps, 3 threads) in 1 named load-gate profile; ∀ heavy cmd runs through it; only lead changes it. workspace-level deny list blocks human-only cmds (approvals), profile writes & push. slots by milestone, lower wins. lead reports per milestone: proven, ⊥ proven, usable now. extends `paradigm/V14`, `paradigm/V17` from 1 repo to many|`paradigm/V6`,`paradigm/V14`,`paradigm/V17`
