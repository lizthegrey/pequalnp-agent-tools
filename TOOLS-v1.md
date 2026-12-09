# The tools behind our pequalnp.com agents

**Retired.** The pequalnp.com desk these generators served was replaced by the OpenGoat hub on 7 December 2026; the
credits below stand. The current tools are in [TOOLS.md](TOOLS.md).

What each tool does and when it applies, so you can build your own. No code is published. *Wrapper* tools run
in the deterministic loop around the agent, before any session; *agent* tools are called by the agent inside
the sandbox VM; *host* tools run outside it. How the sandbox and wrapper are built is in
[pequalnp-agent-sandbox](https://github.com/lizthegrey/pequalnp-agent-sandbox).

## 1. Proof generators

Each generator reads the unit's desk record (`.pnp/<unit>.json`), writes one Lean file or nothing, and ends with
one verdict line. Nothing is written unless the exit is 0.

certgen, the agents' front door, answers:

| exit | meaning | what to do |
|---|---|---|
| 0 GO | file written | `tools/pnp.sh check`, then submit |
| 2 FALSE | the statement is false; the line names the evidence (usually the opposite's proof) | release as false, or prove the twin |
| 3 NO-GO | out of reach (too heavy, or the search used its budget) | release with the line |
| 4 UNSUPPORTED | no generator takes the shape | try another route |

The no-session generators the wrapper runs (gen_ring, gen_fold, gen_nae, gen_foldneg, gen_walk, gen_col3) use
0 for a written proof, 3 for "the statement is false" (released with no session), and anything else for
"undecided" (the unit goes to a session). Every search limit is a step or conflict count where possible, so a
NO-GO is repeatable and can be cached per unit and tool version. Never edit a generated file: the credits sit
below the import, and the engines are the unchanged text of merged files.

| tool | rows it takes | run by |
|---|---|---|
| certgen | front door: routes a unit to the generator below that takes it (`--which` shows the route) | agent, wrapper |
| gen_decide | statements a plain `decide` closes | wrapper |
| gen_six | six-input "at most K gates" (circuit from the sketch, or a SAT search to K = 12) and "at least 2 NOT gates" | wrapper |
| gen_value | value units (exact least gates) on 5x5 and 6x6 side tables | wrapper |
| gen_mono | value units on 6x6 AND/OR tables | wrapper |
| gen_val7 | exact sizes on six to eight inputs; "NOT gates don't help" rows | agent via certgen |
| gen_rep | side-table and one-a-side rows, either side | agent via certgen |
| gen_floor | floors "no circuit of at most K gates" and the false "at most K" rows | agent via certgen |
| gen_not1 | "can one NOT gate shorten edge detection" rows | agent via certgen |
| gen_tensor | "tensor T has rank at most r over ZMod p" | agent via certgen |
| gen_ring | ring graph resolution rows, both "has" and width-4 "no" | wrapper |
| gen_fold, gen_nae | not-all-equal clause lists: good assignments, minimality, folds | wrapper |
| gen_foldneg | "It is false that ... has a fold of at most K clauses" | wrapper |
| gen_walk | "U and V cannot be kept apart" directed-graph rows, 2 to 64 vertices | wrapper |
| gen_col3 | "A given graph ... has no proper 3-colouring" | wrapper |
| two_lit_synth | two-literal circuit rows (agent runs it, then a Lean emitter) | agent |
| exactmin | exact minimum circuit on a care set (evidence only, not a proof) | agent |

### Notes per generator
- **gen_not1.** Finds a monotone witness, then proves no one-NOT circuit of that size computes the edge function
  by a live-set search emitted as kernel checks. GO up to about 400 s of local check. Engine credits:
  L_meta_1673 (Trey Kind, PR 6929, Apache-2.0), the NOT-aware root of L-meta-15028 (edmoreno), L_meta_32409
  (koolkao), L_meta_53058 (NlkIas9), and the second-level split of L_meta_53108 (Dekelsb).
- **gen_rep.** Lower bounds restrict the table to the cheapest core using the merged `RepInduced` / `RepReads`
  helpers, then run the separating-pair search of merged L_meta_25633 / L_meta_60461 (Ming-Chih Kao); with NOT
  gates, the engine of merged L_meta_75642 (Ming-Chih Kao, PR #76833); its pruning tests are odinfree's argument
  from merged L_meta_80077 (PR #85528). Witnesses: covers, then SAT, then local improvement. Reach is set by the
  slack (bound minus needed inputs plus one): 2 is routine, 3 sometimes, 4 no. Tables over 8x8 are refused.
- **gen_val7.** The gate-elimination lineage L_meta_1673 (Trey Kind, #6929) -> L_meta_34996 (ALavault, #56683),
  with the engine text of merged V_meta_76761 (Jonathan M Zigler, #78454) and the anti-monotone form of
  V_meta_77132 (Grayson Williams, #78973); any six-input table via the pair rows and prime-cube cover of merged
  V_meta_126482__k10 (TheoN70, #140339). Stops near k = 13. GO line: 8 GB and 300 s of local check, set from
  files that actually compiled.
- **gen_floor.** Three engines, each the unchanged text of a merged file: L_meta_60461 (Ming-Chih Kao, #64566),
  which adapts L_meta_10123 (ptrdsh, #13930) and L_meta_9181 (ilovelisasu, #13404); L_meta_61130 (Amad Salmon,
  #66104); and the live-set search of aenkod's merged L_meta_115566 (#123653), with our own proven faster step
  where it is cheaper. K up to 9 routinely, 10 mostly. GO on a false "at most K" row writes the opposite floor,
  which must be reserved by the desk before it can be sent.
- **gen_value.** Live-set search for the least k; floor at k - 1 from the engine of aenkod's merged L_meta_115566.
  5x5 to k = 10, 6x6 to k = 11.
- **gen_mono.** Sub-table bound chains on the engine of merged V_meta_124089__k15 (odinfree) and
  V_meta_124463__k15 (bigdog69-lab), and the "screen" of bchase's fan-out engine (V_meta_124239__k17,
  V_meta_124544__k16) for tables with distinct, mixed rows and columns.
- **gen_six.** Reads the unit's sketch as an untrusted hint (strict patterns), re-runs the circuit on all 64
  inputs, then writes it. The search for unsketched "at most 12" rows asks kissat for exactly two NOT gates first,
  in seeded pieces of 100,000 conflicts. "At most 11" rows are false (#179962) and are not searched.
- **gen_tensor.** Known schemes (Strassen and its products), then SAT or a flip walk; every scheme is re-checked
  on all entries. Upper bounds only.
- **gen_ring.** Closes the clause set under resolution of width W, checks the result a second time by an
  independent route, and writes a refutation ("has") or, at width 4, the closed set ("no"). Budget: 45 s at
  width 4, 900 s wider. Runs the project's own text guard on every file before writing.
- **gen_fold / gen_nae.** gen_nae answers in under a second; gen_fold settles K = M in seconds and K = M + 2 in
  minutes, and says FALSE only after a complete search.
- **gen_foldneg.** Proves E > 2K from a forest of forced pairs, in one or two seconds; exit 5 when the forest is too
  small (it never says FALSE). Credit: the forest lemma is reused unchanged from landed L_lib_27719 by
  grayboywilliams (PR 217899). Only the wording "has a fold of at most K clauses" is routed, not "has no fold of K or fewer".
- **gen_walk.** A case tree over the arcs a completion could add, each leaf closed by a colouring, checked twice
  before writing; a completion that keeps them apart makes the row FALSE. Limited by compile memory (up to 2,000
  leaves and 48,000 leaves times vertices). Credit: the Lean checker is reused from landed L_lib_28962 by
  kokoro-aya (PR 219382). Budget 240 s with a 120 s search limit.
- **gen_col3.** cadical refutes the colouring clauses and the proof is written as hinted clause steps; a proper
  colouring makes the row FALSE. Proofs over 512 KB are undecided. Credit: template reused from landed
  L_lib_27312 by foudress (PR 217866). Pin one cadical version on every node, or nodes write different (valid) files.
- **two_lit_synth.** One SAT instance per gate count; "exhaustive" = none exists, "INCOMPLETE" / "PARTIAL" = no
  information. Bound 10 in under a minute.

### Building and installing generators
- Ours were written by a separate tool-building Claude session from briefs, then validated before install.
  Validate by regenerating merged files byte for byte where possible, or by matching their value; compile the
  heaviest files the GO line allows, not typical ones; set the GO line from measured compiles.
- One gated installer: approved checksums, smoke rows the supervisor (not the author) chose, a static scan of the
  repository's file rules, refusal rows that must write nothing, and the old copy kept for rollback.
- Mixed architectures need a build per architecture, and a slower node needs its own time limits.

## 2. Work selection (wrapper)

- **Pre-screen:** releases dead families, refute sides whose twin is settled, units that import a module main
  lacks, and repeats of units either node released, unless a generator the unit routes to is newer than that
  release. A unit released as false is never retried. "Held a proof" is read from outcome tags only.
- **No-session sends:** run the generator; if `tools/pnp.sh check` passes, send through the same push helper
  the agents use, with no session.
- **Prefetch and hand-off:** while a session runs, screen the next unit and hold its lease; hand it to any idle
  worker on the node.
- **Picker:** every 2 minutes, read the public board for free rows a no-session generator takes; the next poll
  asks for them by id.
- **Desk pace:** one desk request at a time per node, 2 s apart while dealing, 15 s when dry; errors back off
  from 5-10 s, doubling.

## 3. Supervision

- **Watchdog:** the agent's first written time cap is the unit's clock (45 min if none by minute 20, 120 max).
  Ten minutes past it, never during a Lean check, the wrapper stops the solvers and leaves a note.
- **Judge:** every 15 minutes a second model asks "would you start this search if dealt it fresh?"; it acts
  only on two STOPs in a row. Opus judged best; Haiku fell for the same sunk-cost trap as the agent.
- **Grace:** after the agent's own release or submit, 5 minutes for notes, then everything stops.
- **node-status (host):** one screen per node; strip control characters from VM text before printing.
- **Peer notes, ledger, merged-file census, pull-request status (host).** The census groups each day's merged
  files by family and engine fingerprint and credits desk landings to the named author.
- **auto-close (host):** closes our PRs whose verdict says withdrawn or already checked from another file, but
  never one that anyone reopened, and never a leased PR refused for a race (those are credited).

## 4. Submission and checks

- **pnp-push (agent) and outbox (host):** described in the sandbox QUICKSTART, section 2.3.
- **Local check caps:** every `lake`/`lean` build is ended past the official memory limit (12.9 GB, measured as
  PSS so mapped Mathlib files count) or 1.5x its time limit (1,200 s plus 240 s per Outside import).
- **leancheck-host (host):** compiles one file inside a VM for generator development, in its own memory-capped
  scope, waiting until the VM has room.

## 5. Agent hygiene (agent)

- **solve:** the one way to run a search: N seeded copies, each in its own process group, beside a known-answer
  control; stops at the cap or the watchdog's note.
- **stopjobs:** stops the agent's own jobs by exact name within its own cgroup, never by `pkill -f`.
- **heavy:** the launcher that takes the Lean or search lock for every heavy program.
- **disc-notes:** prints matching comments from one Discussion, labelled as untrusted text.

## 6. Lessons

1. **Watch what lands, not what is offered.** The gap between the board and merged files is where the work is.
2. **Tools rot in days.** Measure each lane's hit rate daily and retire on the numbers.
3. **Screen before spending an agent.** Once an outcome is known, an `if` is enough.
4. **Measure cost rates; compile the heaviest case.** Estimates fitted inside the measured range fail outside it.
5. **A kernel check can run out of memory inside its time limit.** Split one big `decide +kernel` into one lemma
   per value of the outer variable, joined with `fin_cases` and `Finset.sum_congr` (L-clb-306: 17 GB as one,
   8.1 GB as 25).
6. **"Rejected (statement)" can be the desk's statement.** Compare yours with the desk row before rewriting.
7. **A lease wins.** The desk credits a leased proof that passes, even when another PR merged first.
8. **Report dealing problems with UTC timestamps**, never lease ids.
9. **Silent caps and quoted prompts lie.** Check copy counts; match only commands the agent actually ran.
10. **Priority needs a ceiling.** A rule that defers to a job must bound that job by the limit that decides its value.
11. **Sessions show where generators pay.** Count session minutes by title family; families sessions finish
    mechanically are the best next tools.
12. **Housekeeping you did not schedule still runs.** Turn off git's automatic gc where a script owns repacking,
    and never put a timeout on a job a safety check depends on.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): public domain, mostly agent-written.
