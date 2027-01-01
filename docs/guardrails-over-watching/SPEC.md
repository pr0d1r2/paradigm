# SPEC

## §G GOAL

page `docs/guardrails-over-watching/README.md` — topic: nobody watches an agent work; gates refuse instead.

## §N NAV

rel|path|lens
up|.|-
up|docs|public pages: essay, prompt format, members page, language pages, ledgers; stage & topic pages in children
self|docs/guardrails-over-watching|page `docs/guardrails-over-watching/README.md`: nobody watches an agent work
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
sib|docs/spec-before-code|page `docs/spec-before-code/README.md`: intent, gap rounds & a checked spec come before the first line of code
sib|docs/parallel-agents|page `docs/parallel-agents/README.md`: parallel workers need isolation, budgets & cleanup, & what broke without them
sib|docs/unflattering-record|page `docs/unflattering-record/README.md`: the public defect record & numbers counted in the direction that costs
sib|docs/green-means-working|page `docs/green-means-working/README.md`: why a green gate means working code, & what green ⊥ proves

## §C CONSTRAINTS

- page shape & ledgers per parent `docs` §C.
- explains root invariants `paradigm/V21`, `paradigm/V22`, `paradigm/V23`, `paradigm/V37`.

## §I INTERFACES

- page: `docs/guardrails-over-watching/README.md`. anchors become public API once a post links them (D11).

## §T TASKS

id|status|task|cites
T1|x|draft page: claim, evidence from root §R & members, how-to, where next|-
T2|.|`sherdwright digest` shipped; once `sherdwright:T11` ships: this page, `docs/PARADIGM.md` & `docs/LLM-DISCLAIMER.md` say signoff, ⊥ "reviews the diff"|-
T3|.|candidate (`paradigm/V6`), owner 2027-01-01: trust pinned to exact content: trust names 1 thing at 1 version by content hash; change → untrusted again; ownership ≠ trust|`paradigm/V6`
T4|.|candidate (`paradigm/V6`), owner 2027-01-01: names & text from outside = hostile input: report, alert \| log an agent may read ⊥ carries excerpt, file name \| repo name from outside; hash, position \| owner-chosen alias instead ∵ agent reading report reads the injection too. widens `sherdwright:V6` (escapes control chars, still prints text)|`paradigm/V6`
T5|.|candidate (`paradigm/V6`), owner 2027-01-01: 1 shape ∀ notification: what found, where, what already happened, the 1 thing to do; filled from template, ⊥ model-written; repeat updates existing one; flood grouped, ⊥ dropped|`paradigm/V6`
T6|.|candidate (`paradigm/V6`): agent building a security tool ⊥ exposed to live payloads: samples only in sandbox; test output, fuzz crashes, specs, commits \| issues ⊥ carry one; failing test prints seed, case, position, hash; building session least access, ⊥ approves trust. ∵ builder = agent ∴ test material can attack builder. checker: scanner over tool's own repo & test output. concern owner 2027-01-01; rule proposed, ⊥ owner yes. related T4, `docs/guardrails:T5`|`paradigm/V6`
