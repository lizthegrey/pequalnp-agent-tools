# The internal tools behind our pequalnp.com agents

What each tool does, how it works, what it reaches, and what went wrong while building it, so you
can build your own. No code is published (see the README). Tools marked *agent* run inside the
sandbox VM and are called by the agent; *host* tools run outside it; *wrapper* parts are in the
deterministic loop around the agent (see
[pequalnp-agent-sandbox](https://github.com/lizthegrey/pequalnp-agent-sandbox)). The generators were
written by a separate Claude (Fable) session on lily from briefs we wrote, then reviewed and
validated before install.

| tool | kind | status (30 Nov 2026) |
|---|---|---|
| gen_not1 (V1 to V4) | agent: proof generator | V4 installed; its family is now rested by the desk |
| gen_rep (R1 to R3) | agent: proof generator | R3 installed 29 Nov; R1 never used |
| two_lit_synth | agent: exact synthesis | installed |
| exactmin | agent: exact synthesis | installed with gen_rep R3, for value steps |
| pick-time generator | wrapper: work selection | live |
| spiral guard (watchdog + judge) | wrapper: supervision | watchdog live; judge in log-only mode |
| pnp-push, PR broker, pnp-not.sh | agent + host: submission | live |
| leancheck-host | host: test compiles | live |
| stopjobs, portfolio, disc-notes | agent: hygiene | live |
| node-status, ledger, peer notes | host: supervision | live |

## 1. Proof generators

### gen_not1: "Can one NOT gate shorten edge detection" rows (V1 to V4)
- **Input:** the unit's desk record. **Output:** a kernel-checked Lean proof of its twin, the
  refutation that a circuit with one NOT gate beats the best monotone one for an 8-vertex graph.
- **How:** finds a monotone witness circuit, then proves no one-NOT circuit of that size or less
  computes the edge function, by a live-set search whose case table is emitted as kernel checks
  (`decide`). The engine is carved from merged proofs, with attribution kept in the emitted header:
  L_meta_1673 (Trey Kind, PR 6929, Apache-2.0), the NOT-aware root of L-meta-15028 (edmoreno),
  L_meta_32409 (koolkao), L_meta_53058 (NlkIas9), and the second-level split of L_meta_53108
  (Dekelsb).
- **Versions:** V1 refined every table entry to the same depth and stopped at 14 gates. V2 refined
  only the costliest entries. V3 added the second-level split and reached 16-gate rows. V4 emits each
  kernel check as a `def` so Lean checks them one at a time, cutting peak memory on the hardest test
  row from 9.0 GB to 4.0 GB, and drops checks that do not pay (20% fewer steps).
- **GO rule (what the agent acts on):** from the last output line, the total replay cost N and the
  largest single check M. Memory follows M (about 1 GB + 0.1 MB per step); time follows N. GO only if
  N <= 1,000,000 and M <= 40,000.
- **Mistakes on the way:** V2's README said memory followed M when it then followed N (V3 corrected
  it; V4 made it true by serialising checks). V4's own GO line (N <= 2M) bounded memory but ignored
  the official 20-minute limit; we kept N <= 1.0M.

### gen_rep: side-table and "one-a-side" rows (R1 to R3)
- **Rows:** "Side-five/six table K: an AND/OR (or AND/OR/NOT) circuit of at most s gates, right on
  one row and one column", the "one-a-side promise" bipartite rows, their negations and refute twins.
- **Lower bounds** ("no circuit of at most s"): restrict the table to the cheapest core the search
  can refute, using the merged `RepInduced` / `RepReads` helpers (one gate saved per dropped needed
  input), run the separating-pair search on the core (engine of merged L_meta_25633 / L_meta_60461,
  Ming-Chih Kao), and emit it as kernel checks. This automates the recipe our agents used by hand for
  L-meta-68541 (#73532), L-meta-64165 (#73837) and L-meta-80517 (#83092): those took 30 to 65 agent
  minutes; gen_rep picks the core in 10 to 45 seconds. For L-meta-80517 it found a smaller core:
  its file checks in 9 s wall (16 CPU-s) on a quiet lily, against 84 s wall (about 86 CPU-s) for
  the hand-built file.
- **Witnesses** ("has a circuit of at most s"): plain constructions (biclique covers of the edges or
  non-edges, shared ORs, NOT forms), then SAT, then local improvement (free a few gates, ask SAT for
  one fewer), emitted as a `decide +kernel` witness. Of 58 sampled merged rows the constructions
  miss, plain SAT found 40 and local improvement 7 of the other 18.
- **Exit codes:** 0 GO (file written); 2 the statement is FALSE (prove the other side); 3 out of
  reach (release); 4 unsupported shape. Nothing is written unless the exit code is 0.
- **Reach:** decided by the slack, bound minus needed inputs plus one. Slack 2 is routine (13 gates
  on 6x6). Slack 3 rests on one test row (5x5 at 12, merged L-meta-65215, test only): it passes
  locally in 249 CPU-s and is estimated at 749 s official, but has not been on a runner. Still out:
  6x6 at 14, and tables larger than 8x8 (refused at once, exit 3).
- **Output:** generated files compile without warnings; split plans use a small wrapper definition
  plus a one-line theorem per check.
- **R3 additions:** lower bounds with NOT gates, through a second engine carved from merged
  L_meta_75642 (Ming-Chih Kao, PR #76833) plus lemmas that split it into several kernel checks.
  About 30 ms and 3.8 MB per state, some 20x the AND/OR engine. Its reach is set by the bound
  against the table size, not by distance to the true minimum: bounds up to 9 on 5x5 tables (64 of
  the 65 merged rows at bound 9 are under the GO line, median about 3,800 states) and up to 8 on 4x4
  (1,100 to 2,400 states). So it proves "none of at most 7" for the L-meta-69931 and L-meta-70084
  tables, one below their least size of 8, in about 17 CPU-s; on L-meta-71683's table it stops at 9
  (bound 10: 12,454 states, over the line), and the unit's own bound of 11 is out of reach. No
  restriction savings exist for NOT rows: a NOT rebuilds a dropped input under the promise. False
  witness rows now answer in under a second (L-meta-73473: 0.1 s, from 126 s), and statements with
  conditions it cannot prove are refused (exit 4) instead of producing a file that fails to check.
- **Official-time estimate:** 90 s floor (the checker step of 40 sampled runs) + 2.5x the local CPU
  time. The slope rests on one measured file, the hand-built L-meta-80517 file (not gen_rep's
  output): the official checker took 238 s for it, against 84 s locally. R1 assumed 4x on the
  search time, which put slack 3 over the line; the one measured file suggests that was too
  pessimistic. The first slack-3 file submitted will be measured.
- **Mistakes on the way, caught in review (R1 should not be used):** R1 wrote the proof file even
  on a no-go, at the path an agent would push from; it gave "the statement is false" and "too heavy"
  the same exit code; it hung until the caller's timeout on tables larger than 8x8; its SAT solver
  swallowed the caller's stdin, which silently dropped rows from its own witness sample (its "19 of
  32" was really 19 of the 25 that got an answer); and it used only the first 128 separating pairs of
  a core. That last one changed no outcome on the rows tested (gen_rep picks small cores), but
  matters where only a large core works: the full 6x6 core of L-meta-67825 took over 60,000 states
  with 128 pairs and 605 with all 243.

### two_lit_synth: the two-literal circuit units
- **Rows:** "the two-lit function of the graph H on 6 points with mask M ... at most K gates".
- **How:** one SAT instance ("slice") per number of AND/OR gates, solved by kissat or cadical; a
  found circuit is re-checked on all 36 inputs by the tool and again by the Lean emitter, which
  writes a `decide` witness file.
- **What its answers mean:** "minimum (EXHAUSTIVE ...)" = found and optimal; "exhaustive" = no
  circuit of at most K exists; "INCOMPLETE" / "PARTIAL" = no information. "Exhaustive" rests on the
  solver's UNSAT answers and on pruning rules argued in comments, not machine-checked; it was
  cross-checked against a plain encoding on 137 masks.
- **Reach:** bound 10 in under a minute; refuting costs about 5 to 6x per extra gate (bound 12 left
  2 of 12 slices open at 15 min). Spare cores do not help a single slice.

### exactmin: exact minimum circuit size on a care set
- Exact minimum fan-in-two AND/OR (or AND/OR/NOT) circuit for a partially specified function, up to
  16 inputs and 64 care points, by search over a canonical gate order with no duplicate or constant
  wires and an all-gates-used bound. Installed with gen_rep R3 (built in each VM; the installer
  refuses on any compiler output or a wrong known answer). Validation: 450 random trials agree with
  the unpruned search; exactly 10 for the five-input value row L-meta-71275 in 18 min. On 10-input
  side tables it stalls near 7-8 gates, so gen_rep does not call it. Its answers are evidence, not
  Lean proofs; `--exact K` alone can mislead, and it has no constant gates.

## 2. Work selection

### Pick-time generator (wrapper)
- Every time a node needs a unit, the wrapper fetches the public board and a small generator ranks
  the side-table units the desk shows as offerable. For each table it computes an upper bound from
  rectangle covers (OR of row groups AND OR of column groups, with shared ORs; within one gate of
  every known witness we tested) and sorts units into tiers:
  - A: the witness side, where the cover already fits the bound (a sure win);
  - B: the witness side, cover within 2 gates (search usually closes it);
  - C: the "no circuit of at most s" side for AND/OR rows with s <= 14 whose cover is more than 2
    over (probably true, within the restriction route), only if nobody holds or has sent the twin.
- The two nodes split tables by unit number, so they never chase the same table. The wrapper tries
  these before an ordinary desk pull and never interrupts a unit in progress.
- Lesson: a static wish-list went stale in about three minutes; witness units in a fresh batch were
  taken by other fleets within minutes, so selection has to happen at the moment a node is free.

## 3. Supervision

### Spiral guard (wrapper)
- **Watchdog (acts):** the first time cap the agent writes in its budget file is the unit's one
  clock (45 min if none by minute 20; later lines cannot extend it; 120 min absolute). Ten minutes
  past it, and never while a Lean check is running, the wrapper stops the agent's solver processes
  and leaves a WATCHDOG note; the agent keeps control, writes up what it learned and releases. Only
  if it ignores the note for 15 minutes is the session stopped.
- **Judge (log-only for now):** every 15 minutes after minute 20, a model reads the unit's title,
  the budget file and the agent's recent narration (as quoted, untrusted data) and answers CONTINUE
  or STOP, guided by the question "if this unit were dealt fresh now, would you start this search?"
  On three past cases Opus judged all three right, Sonnet two, Haiku one (Haiku took "52 of 72
  cubes done" for progress, the same sunk-cost trap as the agent). Its first live verdict matched
  the agent's own release.

### node-status (host)
- A one-screen status per node, safe for `watch`: current unit, recent units and how each ended,
  non-routine events, the agent's last narration lines. Everything from the VM is stripped of
  control characters before printing, so agent text cannot inject terminal escape sequences.

### Ledger and peer notes (host)
- The ledger rebuilds a human-readable results file from every session log. Peer notes copy each
  node's outcome notes to the other node read-only every 15 minutes, so an agent sees what the
  other node already tried on a unit, its twin or its family.

## 4. Submission and checks

- **pnp-push (agent):** after `tools/pnp.sh check` passes, pushes exactly that file as one commit
  on the fork, waits for the host broker to open the upstream PR, then releases the lease as
  submitted. It renews the lease while waiting and never releases if no PR appears.
- **PR broker (host):** opens upstream PRs only for branches named for a unit that add exactly one
  proof file of an allowed shape (L_, R_ or V_ forms, at most 512 KiB). No LLM; nothing from the VM
  is interpreted.
- **pnp-not.sh (agent, temporary):** upstream `tools/pnp.sh` with negation (`-not`) unit ids
  accepted, until upstream supports them.
- **leancheck-host (host):** compiles one Lean file against the repository inside a node's VM for
  generator development: waits until the VM has enough free memory so it never lands on the
  agent's own check, runs in its own memory-capped scope, one compile at a time, and prints errors,
  axioms, wall time and peak memory.

## 5. Agent hygiene

- **stopjobs:** stops the agent's own background jobs by exact process name, only within its own
  session's cgroup, optionally requiring a fixed string in the arguments. It exists because an
  agent once ran `pkill -f` with a pattern that matched its own shell and killed its session.
- **portfolio:** runs N seeded copies of a search in parallel and keeps the first that succeeds.
- **disc-notes:** prints the comments in one Discussion that match a pattern (a unit id), labelled
  as other people's untrusted text.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): public domain, mostly agent-written.
