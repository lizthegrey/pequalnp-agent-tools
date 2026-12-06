# The internal tools behind our pequalnp.com agents

What each tool does, how it works, what it reaches, and what went wrong while building it, so you
can build your own. No code is published (see the README). Tools marked *agent* run inside the
sandbox VM and are called by the agent; *host* tools run outside it; *wrapper* parts are in the
deterministic loop around the agent (see
[pequalnp-agent-sandbox](https://github.com/lizthegrey/pequalnp-agent-sandbox)). The generators were
written by a separate Claude (Fable) session on lily from briefs we wrote, then reviewed and
validated before install.

| tool | kind | status (6 Dec 2026, evening) |
|---|---|---|
| gen_not1 (V1 to V5) | agent: proof generator | V5 installed 30 Nov (V4's engine plus a GO/NO-GO verdict) |
| gen_rep (R1 to R5) | agent: proof generator | R5 installed 1 Dec (credit comment below the import); R1 never used |
| gen_val7 (E1 to E6) | agent: proof generator | E6 installed 3 Dec: weight line set from compiled files (8 GB, 300 s); E5: circuit search split by NOT count; E4: six-input exact sizes on any table |
| gen_floor (F1 to F5) | agent: proof generator | F5 installed 1 Dec: a proven faster step for rows with NOT at K = 10 (our own proof text) |
| certgen (U1.4) | agent: one front door to the generators | U1.4 installed 3 Dec: routes two six-input shapes to gen_six; U1.2 (1 Dec evening) routes side-table value units to gen_value; advice and the wrapper call it (the separate fast-path lane was retired 1 Dec: it leased one unit in three days, as other fleets take those rows within minutes) |
| gen_six (S1, S2) | agent: proof generator | S2 installed 4 Dec: adds a circuit search (one kissat, limited by conflicts) for six-input "find a circuit of at most 12 gates" rows; S1 (3 Dec): two mechanical six-input shapes |
| gen_ring (R1 to R4) | wrapper: no-session generator | R4 installed 6 Dec: ring graph resolution rows; writes "has" refutations and, since R4, width-4 "no refutation" proofs |
| gen_fold, gen_nae (fold_f1) | wrapper: no-session generator | installed 6 Dec: not-all-equal clause-list rows (good assignments, minimality, folds) |
| gen_foldneg (F1) | wrapper: no-session generator | installed and routed 6 Dec evening: "It is false that ... has a fold of at most K clauses" rows |
| gen_walk (W1, W2) | wrapper: no-session generator | W2 installed 6 Dec evening: two-walker "cannot be kept apart" rows, 2 to 64 vertices (W1, afternoon: 30) |
| gen_col3 (C1) | wrapper: no-session generator | installed and routed 6 Dec evening: given-graph rows with no proper 3-colouring |
| gen_value (Q1) | agent: proof generator | installed 1 Dec evening: value units on 5x5 and 6x6 side tables |
| gen_tensor (W1) | agent: proof generator | installed 1 Dec, before any tensor unit was posted |
| two_lit_synth | agent: exact synthesis | installed |
| exactmin | agent: exact synthesis | installed with gen_rep R3, for value steps |
| pick-time generator | wrapper: work selection | retired 1 Dec: 8 leases in about 145 tries over three days, as the desk stopped dealing its rows |
| two workers per node, heavy (search and Lean locks), Lean first | wrapper + agent: scheduling | live since 3 Dec evening on both nodes |
| no-session worker (third per node) | wrapper: scheduling | live since 5 Dec on both nodes: generators only, never a session; hands units it cannot settle to an idle session worker |
| hand-off to any idle worker, model choice | wrapper: scheduling | live 6 Dec on both nodes |
| Lean time cap (1.5x the official limit) | wrapper + agent: checks | live 6 Dec on both nodes, beside the 5 Dec memory cap |
| spiral guard (watchdog + judge), 5 min grace | wrapper: supervision | both act (judge only on two STOPs in a row); grace since 1 Dec |
| pnp-push, outbox, mirror, GitHub read proxy | agent + host: submission | live; no GitHub token in the VM since 30 Nov; one send path since 1 Dec (PR broker and pnp-not.sh retired) |
| certgen-install, certgen-scan | host: generator installs | live since 1 Dec |
| leancheck-host | host: test compiles | live |
| solve, stopjobs, disc-notes | agent: searches and hygiene | solve live since 1 Dec (portfolio is now a shim over it) |
| node-status, ledger, peer notes, auto-close, pnp-gh-status | host: supervision | live |

## 1. Proof generators

### gen_not1: "Can one NOT gate shorten edge detection" rows (V1 to V5)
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
  row from 9.0 GB to 4.0 GB, and drops checks that do not pay (20% fewer steps). V5 keeps V4's
  engine byte for byte and adds a verdict: its last line starts with GO or NO-GO and gives an
  estimated local check time; a NO-GO exits 3 and writes no file.
- **GO rule (what the agent acts on):** V5's verdict, GO up to about 400 s of local check time (a
  choice a fifth below our one failure, not a derived limit); after a GO, the advice's send rule on
  the actual check time still decides.
- **Mistakes on the way:** V2's README said memory followed M when it then followed N (V3 corrected
  it; V4 made it true by serialising checks). V4's GO line (replay cost N <= 2M, then our N <= 1M)
  was wrong: L-meta-51996 at N = 975k checked in about 10 min locally and ran past the official 20
  minutes twice. Merged files of the family that passed take 407 to 633 s here and our failure 514
  s, so local time does not cleanly predict the verdict; Lean's profiler puts all of them at 95-96%
  kernel time, so that does not separate them either. Four attempts to speed V4's check (narrower
  words, a one-pass doubling step, the gen_val7 engine, lemma-form checks) gave nothing when compiled.
  So V5 is not faster: in practice it hands these units back in about 3 minutes with a reason. We
  asked the desk (#123568) whether the 997 seven-vertex sub-graph bounds that 7,000 merged 8-vertex
  files each re-prove could be made citable; the answer was "yes in principle, later".

### gen_rep: side-table and "one-a-side" rows (R1 to R4)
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
  on 6x6). Since R4, slack 3 works on 6x6 at 14 gates for three of six merged rows tested (24 to 129
  CPU-s, 160-173 KB files); slack 4 does not. Tables larger than 8x8 are refused at once (exit 3).
- **R4 addition:** before expanding a search state, a rectangle test and a class-labelling test
  drop states that cannot succeed. The argument is odinfree's, from merged L_meta_80077 (PR #85528),
  the only general slack-4 floor on 6x6 so far; it is re-proved for our engine's words and credited
  in every file. On that row's core it cuts the expanded states from over 3.4 million to 983, but
  each test is slow in the kernel: the forced slack-4 file did not finish within 2,443 CPU-s. The
  first estimate (100-200 CPU-s) was 10x too low, because it priced every kernel step like one number
  operation.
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
  pessimistic. The first slack-3 file submitted will be measured. In production, R3's first GO
  (L-meta-73490, slack 1, 8 s locally) was accepted and credited; its runner time was not visible.
- **Mistakes on the way, caught in review (R1 should not be used):** R1 wrote the proof file even
  on a no-go, at the path an agent would push from; it gave "the statement is false" and "too heavy"
  the same exit code; it hung until the caller's timeout on tables larger than 8x8; its SAT solver
  swallowed the caller's stdin, which silently dropped rows from its own witness sample (its "19 of
  32" was really 19 of the 25 that got an answer); and it used only the first 128 separating pairs of
  a core. That last one changed no outcome on the rows tested (gen_rep picks small cores), but
  matters where only a large core works: the full 6x6 core of L-meta-67825 took over 60,000 states
  with 128 pairs and 605 with all 243.

### gen_val7: exact sizes on few inputs, and "NOT gates don't help" rows (E1 to E6)
- **Rows:** value units "The 7-input function with table T has an AND/OR/NOT circuit of fan-in two
  with at most VALUE gates, and none smaller" (the desk's largest pool on 30 Nov), and (E2)
  "Increasing seven-input function with table T: each fan-in-two AND/OR/NOT circuit for it has an
  AND/OR one no larger". Six and eight inputs work too.
- **How:** the gate-elimination lineage L_meta_1673 (Trey Kind, #6929) -> L_meta_34996 (ALavault,
  #56683), with the engine text of merged V_meta_76761 (Jonathan M Zigler, #78454) and the
  anti-monotone form of V_meta_77132 (Grayson Williams, #78973), the input count made a parameter.
  The lower bound is the search itself as a kernel check; the same search at k gates yields the
  witness, so it finds k itself. SAT is only a fallback.
- **Validation:** all 113 merged six-input files of that family regenerate byte for byte; on the
  board, 136 of 139 sampled value rows were GO at k = 7 to 13, generated in seconds, and the files
  check in 20 to 50 s with standard axioms. Its GO line is 100 s on a quiet machine.
- **Where it stops:** k above about 13 (one more gate costs 10x the steps), functions that are
  neither monotone nor the NOT of one (exit 4), and more than 8 inputs.
- **A brief we got wrong:** we pointed the toolsmith at a Discussion describing seven-input files;
  none had merged yet, and the "row law" it described was not what the merged files do. The tool
  was built from merged six-input files instead.
- **E4 (2 Dec): six-input exact-size rows on any table.** E3 answered "unsupported" on tables that are
  neither monotone nor the NOT of one. E4 adds those, with the same engine text (about 140 merged files of
  the family already run it on such tables) plus the pair rows and prime-cube cover of merged
  V_meta_126482__k10 (TheoN70, #140339), credited below the import. The floor half refutes k - 1 gates;
  the circuit half is the engine's own search at k, then a SAT call. Every limit is a step or conflict
  count and the clock is never read, so the same record gives the same verdict and bytes on a quiet or a
  busy machine, and a NO-GO can be cached. Every answer E3 gave is unchanged, byte for byte.
- **E5 (2 Dec, late): the circuit search split by the number of NOT gates.** E4 asked the solver once
  for "a k-gate circuit with NOT" (about 8 minutes when it found nothing). E5 asks the same question
  briefly, then "exactly 2 NOT gates" with four seeds, then exactly 1, 3, 0 and 4 or more, up to four
  solver processes at once. A miss ends in 200 to 270 s on lily instead of 480 to 670 s. Fixing the NOT
  count found circuits the single call had not, and whether a run finds one depends on the seed, not only
  the question, hence several short seeded runs rather than one long one. A NOT count named in the desk's
  sketch is read as a hint for which count to ask first (one number, checked; it never changes k, and any
  circuit is evaluated on all 64 points before use). Reach on the merged tables of the family: 51 of 65
  (E4: 50).
- **E6 (3 Dec): the weight line, measured instead of guessed.** E5 refused four fresh six-input units as
  "too heavy to check" although it held the value, the floor and the circuit. Others merged all four within
  about an hour, two of them on the same engine text. We compiled both of those merged files and our own four
  on lily: ours peaked at 5.1 to 7.8 GB in 56 to 170 s, lighter than the merged ones (8.7 GB, and one that
  passed the official check was killed at our 12 GB cap). E6 changes only the GO line on this family: a file
  is sent when its estimate is within 8 GB and 300 s of local check time, anchored on those compiled files.
  Lesson: set a generator's own refusal line from files that actually compiled (yours and merged ones),
  not from a model; ours was too cautious by about a third.
- **Where E4 to E6 stop:** the k >= 14 tail. None of the nine open six-input units we tried was in reach; they
  need a 13-gate floor that is too heavy to emit. Other contributors' engines are closing those.
- **Per-node limits (wrapper):** on daisy (aarch64) kissat ran about 4.2x slower than on lily, so a miss would
  pass a 600 s limit and never be cached. There the wrapper gives the pre-check 1200 s and runs all nine
  solver questions at once; on lily it stays 600 s with four at a time.

### gen_floor: floors "no circuit of at most K gates" (F1 to F4)
- **Rows:** one-a-side floors ("no AND/OR circuit of fan-in two with at most K gates represents the a
  by b graph with mask M on the one-a-side promise") and the false "at most K" rows they refute (F1);
  two-lit floors with NOT gates, and one-a-side floors with NOT gates on 4 by 4 (F2).
- **How:** one tool, two engines, each the unchanged text of a merged file with this unit's data:
  F1 is merged L_meta_60461 (Ming-Chih Kao, #64566), which adapts L_meta_10123 (ptrdsh, #13930) and
  L_meta_9181 (ilovelisasu, #13404): a restriction plus separating-pair argument, its first step cut
  into kernel checks that each fit the memory line. F2 is merged L_meta_61130 (Amad Salmon, #66104):
  a search over the sets of live wire values, NOT included. Credits sit in a comment below the import.
- **Validation:** merged L_meta_60461 and 60473 (F1) and L_meta_61130, 60587 and 60952 (F2)
  regenerate byte for byte (statement brackets aside); 18 of 29 rows our agents had released came
  back GO and every file checks (F1 7 to 72 s, F2 3 to 220 s, up to 5.5 GB; standard axioms).
- **A false row is evidence, not a unit file:** GO on an "at most K" row writes the opposite floor
  beside the unit record (`tools/pnp.sh submit` refuses a unit while another file in the tree is new).
  The opposite unit has to be reserved by the desk before it can be sent.
- **Where it stops:** F1 does every K up to 9 and 282 of 283 merged floors at K = 10; K = 11 almost
  never (one kernel check would exceed the memory line). F2 stops at K = 8 (K = 9 has 5.4 million
  search states).
- **F3 (third engine):** the live-set search of aenkod's merged L_meta_115566 (#123653), with NOT as a
  one-input step, for side-five tables ("right on one row and one column") with or without NOT, and
  for one-a-side and two-lit rows one gate past F2. Gate: merged L_meta_115566, 115568 and 115575
  regenerate byte for byte from their statements; F and F2 output unchanged. Side-six tables stay out
  of reach (K 13 to 14 would need 10^7 to 10^9 states against a line near 10^4).
- **F4 (a correction):** F3 priced every search step the same; on rows with NOT at K = 10 a step costs
  up to twice that in memory, so a few rows would have been told GO and then run out of memory in the
  agent's check. F4 uses measured rates and smaller checks; no output changes, no new reach. Sampling
  more pairs (all instead of 63) brought no known NO-GO row into reach, so it stays off.
- **F5 (our own proof text):** the NOT engine's search step, restructured (cheap cut tests first, a cheap
  necessary condition in front of the end-game test), is about twice as fast and 2.3 times lighter in the
  kernel. It is proven equal to the engine's step (stepF3_eq) and its search to the engine's search (nopt3_eq):
  835 lines, standard axioms, in every file it writes. It is used only where F4 is out of reach on cost, so all
  earlier output is byte for byte. Two K = 10 rows with NOT came into reach (308 s and 451 s checks); a third
  compiles when forced but is still priced out by an honest memory estimate.
- **Backsolve:** run over all 497 units our agents had ever held: 28 GO, but almost all were already
  withdrawn or claimed by others; contributors list opposites in batches of up to 200, first come by
  post time, so a refutation is worth asking for only if nobody listed the unit first.

### gen_tensor: tensor rank witnesses (W1)
- **Rows:** "the tensor T has rank at most r over ZMod p" for a table of entries or for the n by n matrix-product
  tensor (`PEqualNP.TensorRank`, added to the repository on 30 Nov with no unit using it yet). Built ahead of the
  units on purpose: the desk mints units from new definitions, and the first day of a family is the one that pays.
- **How:** known schemes first (Strassen for 2 by 2, Strassen inside Strassen for 4 by 4, a fiber scheme for any
  n), then SAT over GF(2) with cryptominisat, a flip walk over GF(p), and sign lifting for the integers. The 23-term
  3 by 3 scheme is one the tool found itself rather than one typed from memory, and it is re-checked on all 729
  entries every time it is used. The Lean file lists the terms and checks the sum with `decide +kernel`, split into
  slices when large so memory stays that of one slice.
- **Validation:** 2 by 2 at rank 7 and 3 by 3 at rank 23 over ZMod 2, 3 and the integers, 4 by 4 at 49, 5 by 5 at
  125 (278 s, 3.2 GB), and random small tables, all compiled with standard axioms.
- **Where it stops:** below the known schemes (3 by 3 under 23, 4 by 4 under 49) the search is luck, and lower
  bounds are not attempted. A failed search never claims the rank is higher.

### gen_value: value units on side tables (Q1)
- **Rows:** value units that ask for the exact least number of gates of a 5 by 5 or 6 by 6 side table ("needs
  exactly VALUE AND/OR/NOT gates", with or without "on one active row and one active column"). On the evening
  of 1 Dec these were 243 of the desk's 250 offerable units, and other contributors had merged about 850 of them.
- **How:** the live-set search finds the least k; the file holds a circuit of k gates, checked on every cell, and
  a floor at k - 1 from the live-set engine of aenkod's merged L_meta_115566 (credited in the file), with our own
  proven faster step where it is cheaper. The wrapper runs it before starting a session, so only units it can
  finish reach an agent; anything else is released at once.
- **Validation:** the merged files are hand-built by many contributors (over 150 different structures), so a
  byte-for-byte match was not available. Instead, on 48 tables with a merged value the tool answers GO on 27 and
  finds the merged k on all 27, and 9 of its files compiled with standard axioms (the heaviest 370 CPU-s, 3.6 GB).
  Two cost rates were wrong on the way and were caught by compiles that ran out of memory, before install.
- **Where it stops:** 5 by 5 up to k = 10; 6 by 6 up to k = 11 (0 of 12 edge tables at the next k). Most 6 by 6
  units with no NOT gates need k = 12 to 16, which takes a stronger engine than ours (next work: adopting the
  compact engine that merged files at k 15 to 16 share, credited).
- **First day (2 Dec):** no GO on either node. Every side-table value unit dealt to us was a 6 by 6 table past
  k = 11. Asking the desk for value units only (`next --kind value`) for an hour dealt the same 6 by 6
  tables: no 5 by 5 units and none of the seven-input family, the largest value family on main. So the 5 by 5
  reach has not paid yet, and the 6 by 6 work below is what matches what we are dealt.

### gen_mono: value units on 6 by 6 AND/OR tables (Q2, installed 2 Dec)
- **Rows:** "Six-by-six table T ... needs exactly VALUE AND/OR gates", the 6 by 6 family with no NOT gates.
  On 1-2 Dec others merged about 380 of these in 12 hours at k 10 to 17 (mode 16); we merged none.
- **How, two routes:**
  - a chain of sub-table bounds on the compact engine shared by merged files at k 14 to 16 (credited in each
    file: V_meta_124089__k15, odinfree; V_meta_124463__k15, bigdog69-lab);
  - for tables where every row and column holds a 0 and a 1 and no two are equal, the "screen" of bchase's
    fan-out engine (V_meta_124239__k17, V_meta_124544__k16): a counting argument with no search certificate,
    in files of 160 to 190 KB. Our port regenerates bchase's 20 screen-only merged files byte for byte.
  The circuit of k gates comes from the tool's own search. Searches are limited by candidate counts, not
  wall-clock time, so a unit always gives the same file.
- **Validation:** on 55 merged tables the tool gives the merged k on 53 (k 10-14: 35 of 35; k 15: 10 of 10;
  k 16: 8 of 10) and never a different k. GO is limited to files no heavier than ones that have compiled:
  every route's heaviest compiled file is 3.6 GB and about 200 CPU-s; screen files about 1.1-1.5 GB and
  under 100 s. Two k 16 chain files predicted at 3.3-3.6 GB were killed at 6 GB in a compile window, before
  install; the memory model was refitted and both tables now go through the screen.
- **Lesson:** a cost estimate fitted inside the measured range can be far too low outside it. Compile the
  heaviest files the line allows before handover, not the typical ones.

### gen_six: two mechanical six-input shapes (S1, installed 3 Dec)
- **Rows:** "the six-input function with table T has an AND/OR/NOT circuit with at most K gates" (the circuit
  size alone), and "every circuit for table T has at least 2 NOT gates". A survey of the merged files found
  2,513 of these in 12 hours.
- **How:** for the first, the unit's own sketch spells out a circuit. gen_six reads it as an untrusted hint
  (strict patterns, a list of banned words), re-runs it on all 64 inputs, counts the gates, and writes the
  text of one of our merged files with that circuit. For the second, it finds four inputs on which the table
  reads 1, 0, 1, 0 in a chain and writes the text of another merged file. Python only, under a second a unit.
- **Validation:** 46 tests; 14 generated files compiled (2 to 4 s, under 650 MB); the patterns match all
  2,513 merged statements of the two shapes, and a chain exists for every one of the 1,255 merged floor
  tables; on the board, 29 of 29 open upper rows came back GO.
- **What it is worth:** in our last 48 hours of deals it would have covered 10 units, which our agents had
  already sent by hand in about two minutes each. These rows leave the desk within minutes (28 of 29 within
  half an hour, each with one to three open pull requests), so its value is speed and session time, not new
  units.

### gen_six S2: a circuit search for six-input "at most 12 gates" rows (installed 4 Dec)
- **Rows:** "Find a circuit of at most K gates for six-input table T" with K at most 12, whose sketch names
  no circuit. On 4 Dec the desk posted 704 of these; others landed hundreds overnight while our pre-screen
  released them, because our agents had found none by hand.
- **How:** it asks a SAT solver (kissat, one process, one core, under 100 MB) for a circuit with exactly two
  NOT gates first: 58 of 59 merged circuits of this family had exactly two. The search runs in pieces of
  100,000 solver conflicts with different seeds, up to a fixed total. Every limit is a number of conflicts,
  not seconds, so a "no" is repeatable and can be cached. A circuit the solver returns is re-run on all 64
  inputs before any file is written.
- **Validation:** on 20 fresh tables used for no design choice, 13 found within 600,000 conflicts (6 within
  100,000); 0 false finds in 39 (each re-checked by the project's format rules, a statement comparison, an
  independent gate replay and a compile, 3 to 8 s and under 600 MB each); 0 of 12 old tail rows.
- **Where it runs:** the wrapper calls it before any session on these rows: 600,000 conflicts on the faster
  node (about a minute for a "no"), 250,000 on the slower one (about two to five minutes). A "no" is cached
  per unit, install and limit; a stopped or failed search is never cached.
- **Not searched:** "at most 11 gates". Two independent exhaustive searches by other contributors (#179962,
  #179768) found no table in the 4 Dec batch with an 11-gate circuit, so those rows are false.

### gen_ring: ring graph resolution rows (R1 to R4, 6 Dec)
- **Rows:** "Ring graph, K rings of M places, starts at places S and T of the innermost ring: its clause set
  has (a / no) resolution refutation with W literals a clause". On 6 Dec they were the largest family reaching
  our sessions: 25 sessions, about 600 minutes, three pull requests.
- **How:** it builds the clause set, closes it under resolution restricted to width W (a C core), and then
  checks the result a second time by an independent route before saying anything. A closed set that reaches
  the empty clause is a refutation and is written as a "has" file; a closed set without it proves "no".
- **R1 to R4 in one day:** R1 (morning) wrote "has" files only; R2 replaced the second check with C (a false
  width-5 row in 1.5 to 3 minutes on a loaded VM instead of 11 or more); R3 raised the graph size from 400 to
  2,000 vertices; R4 writes the true "no refutation" rows at width 4 (closed sets up to 21,600 clauses, files
  up to 512 KB) as lists of clauses checked in parts by `decide +kernel`. The part form is
  `def partN : PLift (... = true) := PLift.up (by decide +kernel)`, because the project's guard refuses the
  `Elab` option that would otherwise be needed.
- **Validation (R4):** 124 smoke records, 62 GO and 62 FALSE; the 41 width-4 "no" files compile in 87 to 159 s
  at up to 1.5 GB with only the three standard axioms; seven files built on deliberately damaged tables were
  all refused by Lean in 3 to 5 s; and the project's real guard script, run on its output, caught a double
  quote inside a comment that our own word list had missed. The generator now applies the guard's text rule
  to every file before writing it.
- **Where it runs:** the wrapper runs it before any session, with a budget by width: width 4 gets 45 s,
  wider rows 900 s (one row went to a 54-minute session after a 45 s budget). FALSE releases the row with no
  session; "the statement holds by our search" with no file (wider "no" rows) releases it as other, since a
  session cannot write that proof either.

### gen_fold and gen_nae: not-all-equal clause lists (fold_f1, 6 Dec)
- **Rows:** "A given list of N variables and M not-all-equal clauses has (no) good assignment", "...: removing
  any one clause leaves a good assignment" (gen_nae, under a second) and "... with no good assignment has a fold
  of at most K clauses" (gen_fold).
- **Why:** in the 48 hours before, 24 sessions on fold rows ended with 20 "seems false" and no proof sent.
- **gen_fold** settles K = M in up to 21 s and K = M + 2 in up to about 7 minutes; it says FALSE only after a
  complete search (K at most M + 2), and such rows are released with no session.

### gen_foldneg: "It is false that ... has a fold of at most K clauses" (F1, 6 Dec)
- **Method:** pairs of occurrences of one variable that every fold must put on the same fold variable, each
  with one assignment as its witness. A forest of E such pairs forces E <= 2K, so E > 2K proves the row. The
  search takes one to two seconds and is exact for any list; when the forest is too small it says nothing
  about truth (exit 5).
- **Credit:** the 378-line Lean proof of the forest lemma is reused unchanged from landed L_lib_27719 by
  grayboywilliams (PR 217899), credited in every file by a comment and a theorem.
- **Measured:** four of the eight open rows of this shape were written (30 to 35 KB, 7 to 12 s, under 0.9 GB);
  one of them we sent under a lease the same evening. The other four need a case-split template or new
  mathematics. It also re-derives 14 landed rows as a cross-check.
- **Routing:** the wrapper tries it before a session on rows titled "It is false that: A given list of ...
  not-all-equal clauses with no good assignment has a fold of at most K clauses". A written proof is checked
  and sent with no session; exit 5 hands the unit to a session as before. The older wording "has no fold of K
  or fewer clauses" is not routed.

### gen_walk: two walkers that "cannot be kept apart" (W1, W2, 6 Dec)
- **Rows:** "A directed graph on N vertices, M arcs, U and V cannot be kept apart: adding arcs until each vertex
  has three out-neighbours always lets them be kept apart". In one day sessions sent 33 of them by hand,
  about 240 minutes, each copying and patching the previous session's kit.
- **How:** a case tree over the arcs a completion could add, each leaf closed by a colouring, checked twice
  before writing; the Lean checker is reused from landed L_lib_28962 by kokoro-aya (PR 219382), credited in
  every file. A completion that keeps them apart is a counterexample, and the row is released as false.
- **W1 to W2 in one afternoon:** W1 took up to 30 vertices and 600 leaves. Within an hour of routing, a new
  block was posted with 76 rows of 31 to 40 vertices, and one 25-vertex row needed 727 leaves. W2 takes 2 to
  64 vertices and up to 2,000 leaves (and at most 48,000 leaves times vertices), with a tie-break rule that
  makes trees about 10% smaller (the 727-leaf row became 343).
- **What limits it:** compile memory, not the 512 KB file limit: about 0.4 GB plus 0.107 GB per 1,000 leaves
  times vertices on all nine measured compiles, so the leaf limit sits at about 5.5 GB. Above 30 vertices the
  cost is search time: median 3.8 s, slowest 35 s on x86, several times that on the arm node. The wrapper
  gives it 240 s with a 120 s search limit.
- **Validation:** every one of 810 landed rows gets a tree that passes the second check; 41 of 44 real 31 to
  40 vertex rows get a tree, files 7 to 28 KB. The three misses go to sessions.
- **Racing a session:** two walker sessions were already 40 to 48 minutes in when W2 was installed. W2
  settled both in 10 and 35 s. One session had a checked file of its own by then and sent it; for the other
  we put W2's file in place, checked it and sent it under the session's lease, and the wrapper stopped the
  session at its next lease renewal (the lease came back gone).

### gen_col3: given graphs with no proper 3-colouring (C1, 6 Dec)
- **Rows:** "A given graph on N vertices and M edges has no proper 3-colouring". Sessions spent 28 on this
  family by 6 Dec.
- **How:** cadical refutes the colouring clauses, and the proof is written as clause steps with hints that
  Lean checks; the template is reused from landed L_lib_27312 by foudress (PR 217866), credited in every
  file. If a proper colouring exists, it is checked on every edge and the row is released as false.
- **Measured:** under 2 s a row (8 s for one too big for a file). A proof over 512 KB is undecided and goes
  to a session; six of eleven open rows needed 0.8 to 1.3 MB. On all 1,050 landed rows: 1,023 written, 27
  too big, no faults. Compiles of 521 to 1,382 steps took 78 to 174 s at 1.3 to 3.0 GB, and the peak does
  not follow file size. Two deliberately wrong files were refused by Lean.
- **Same bytes on both nodes:** the file depends on cadical's proof, so a different cadical writes a
  different (equally valid) file. Both our VMs have 2.1.3, and the smoke hashes matched.

### Measured and not built: a finder for "one NOT gate saves two gates" (3 Dec)
- **Rows:** six-input witness units asking for a circuit with at most one NOT gate that beats a merged
  monotone optimum by 2 or 3 gates. About 70 were open on 3 Dec.
- **Three negative measurements:** splitting the SAT question by the NOT gate's position found nothing in
  1M conflicts (12 questions on three tables with a known circuit); giving kissat the NOT gate's whole
  function from the merged witness found 0 of 8 known circuits in 300,000 conflicts, the same as asking
  plainly; with each known circuit pinned, all 8 came back satisfiable, so the encoding was right and the
  misses were the solver's.
- **And many of these rows are false:** on 214 merged tables with both optima known, one NOT gate saves 0
  gates on 41 and 1 gate on 67. The advice gives these units 10 minutes and then a release with whatever
  bound was found; one session had spent 55 minutes and 7.5 CPU-hours on one.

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
- Retired 1 Dec: it worked while the desk dealt side-table witness rows, then the desk moved to value units
  and other fleets took what was left within minutes (8 leases in about 145 tries over three days, none in
  the last evening). A local maximum: right for a few days, then not. Value units are now screened by
  gen_value before a session instead.

### Pre-screen (wrapper, since 2 Dec)
- Before any agent session the wrapper releases units whose outcome we already know:
  - dead-family ids, plus title shapes nobody has certified (candidate-family graphs, general-n
    statements, eight-input vertex cover with parity outputs, the six-input monotone "False:" side,
    ten-vertex C4-free rows, and six-input "find a circuit of at most 11 gates" rows, shown false by
    exhaustive searches (#179962); "at most 12 gates" rows go to gen_six S2 first instead, since 4 Dec);
  - since 4 Dec: any unit worth the desk's full 14,400 points (about 200 of our sessions on them sent no
    proof), unless the desk reserved it for us; the projective-plane rectangle covers (21 by 21, 25 by 30,
    31 by 31) and Res(⊕) refutation sizes on pigeonhole formulas (open problems, still worth sessions if
    their points drop); six-by-six one-NOT find rows at 13 or 14 gates (none of ours landed; the best
    found was 15 or 16); and exact-minimum rows "An optimal N-gate circuit ... for six-input table T"
    (they need a lower bound; none of the 68 dealt to us was landed by anyone);
  - the refute side of "Can one NOT gate shorten edge detection" rows, when the positive twin is on
    main, checked on the desk, has an open pull request, or is not listed (it can't be taken, only banked);
  - units either node released before (the other node's notes count once they name the unit), unless the
    earlier outcome held a proof, or a generator the unit actually routes to (`certgen --which`) was
    installed after that release. For a unit no generator takes, only a change to certgen's routing
    counts. The first version counted any newer tool, which let through sessions that could only
    repeat the same NO-GO.
- Why: on 1 Dec each node took about 20 one-NOT refute units, plus a few dead-family units a day, out
  of roughly 180 dealt. Every one cost a 3-10 minute paid session that ended in the same release. The
  sessions were how we learned the answers; once an answer is settled, an `if` statement is enough.
- A one-NOT refute unit whose twin is free still gets a session, since gen_not1 may prove the twin.
- Since 3 Dec, a unit either node released as false is released again with no session, whatever was
  installed since. The first version skipped any outcome line containing "BANK", meant for held proofs; an
  agent that refuted a unit by proving its twin wrote that the twin proof was "BANKED", so the same unit
  got a second paid session (L-meta-130990). The one exception: a one-NOT refute unit whose twin is free
  and whose generator is newer than the release.
- Since 4 Dec, "the earlier outcome held a proof" is read from the outcome line's tags (the words before
  " | "), not its text. An agent that released `other` and wrote that it had "BANKED" its notes got the
  unit back seven hours later for an 11-minute session with the same UNSUPPORTED answer (L-meta-133968).
  That agent also counted an updated solver (exactmin) as a new tool; the advice now defines a new tool
  the way the wrapper does: a generator on the unit's `certgen --which` route, installed after the release.
- Dry run on units re-dealt on 1 Dec: a unit dealt five times, and one the other node had already given
  up on, are now released with no session. Three whose last release came before a certgen routing update
  get one more session each.

### Prefetch and prove-only polling (wrapper, since 4 Dec)
- **The problem:** each worker sat idle about a third of the time, between sessions. Only about 4% of the
  units the desk dealt us were worth a session (the rest were released by the pre-screen above), so
  finding the next one took about a dozen minutes of polling.
- **Prefetch:** while a session runs, the worker polls the desk in the background, screens each unit the
  same way, and keeps the first one that would get a session, renewing its lease every 4 minutes. It works
  in its own small checkout (`tools/` only), so the session's tree never sees another unit's files; that
  checkout is read-only inside the sandbox. When the session ends the kept unit starts at once; the time it
  waited is not counted against its session budget, but the desk's own deadline still runs from when the
  lease was taken. One unit per worker, so each worker holds at most two leases at a time.
- **Prove units first:** the poll asks the desk for prove units. In the 3 hours before the change, refute and
  value units were about 45% of what we were dealt and led to no session. When the desk has no prove units
  left (evening of 4 Dec) the poll alternates prove and plain requests, so new families still reach the
  pre-screen; we go back to prove only when prove supply returns.
- **Supply:** on 4 Dec about 97% of the units the desk could deal were in families we release, so slots can
  still be idle; prefetching hides the search, it does not add units.
- **Hand-off to any idle worker (6 Dec):** a unit held in one worker's queue used to wait for that worker's
  session to end, even with a sibling idle. Now, every 30 seconds while holding a unit, the prefetch loop
  looks for a sibling worker that is running, holds no unit and has no session, and moves the unit (and its
  queue markers) into that worker's checkout under a lock; the sibling renews it and starts it on its next
  loop. A hold or a no-hand-off flag file turns it off.

### No-session sends, the picker and the desk pace (wrapper, 4 Dec)
- **No-session sends:** many units are settled by a deterministic generator alone. Before starting a
  session, the wrapper runs the decide generator (statements a `decide` proof closes) and then the
  six-input generator; if one writes a file and the official checker command passes it locally, the
  wrapper sends it through the same push helper the agents use, with no LLM session at all. A failed
  check goes to a session as before. On 4 Dec this sent about 170 proofs per node in 6 hours, most of
  them in seconds; the four workers were idle more than they were busy.
- **The picker:** every 2 minutes a small program reads the public board, finds rows of the shape the
  decide generator handles, and the next poll asks for one of them by id. Other fleets usually took them
  first (1 leased, 32 taken by others in an afternoon), so it adds little while the desk deals plenty.
- **Desk pace:** every request the wrapper makes to the desk (poll, release; heartbeats excluded) takes a
  turn under one lock per node, at most one per gap. The gap went 6, 4, 3 and then 2 seconds on 4 Dec,
  one step at a time while we watched for errors; at 2 s the only errors were the desk restarting. The
  gap is read from a file on every request, so a change needs no new wrapper. The lock is held by a
  sleeping process on the monotonic clock: the first version compared wall-clock stamps, and the VM's
  clock read across CPUs can step back, which skipped waits.
- **Dry pace:** after a poll that finds nothing, the node marks itself dry and polls once per 15 seconds
  (instead of each worker waiting out the desk's "ask again in about 300 seconds"); the first poll that
  gets a unit clears it. A poll that finds nothing at one filter but names a free unit at another is not
  dry. A new batch is noticed within seconds, at a quarter of the busy request rate.
- **Desk errors:** a failed desk call is retried after 5 to 10 seconds, doubling while errors continue
  (at most 5 minutes). It was 30 seconds, which cost throughput every time the desk restarted.
- **Supply decides the rest:** with sessions rarely needed, the limit is how fast the desk deals and how
  much of what it deals is in reach. A third worker per node was considered and not added: the workers
  were waiting on the desk, not on each other. On 5 Dec we added a third worker of a different kind, one
  that never runs a session (below).

### Two workers per node (wrapper and agent, since 3 Dec)
- **What:** each VM runs two identical workers (four in all), each with its own service, its own
  hard-linked checkout and its own sessions, under one shared memory cap (RAM minus 2.5 GB). The design and
  setup are in the sandbox QUICKSTART, section 2.7.
- **heavy (agent):** a launcher that every CPU- or memory-heavy program goes through: the generators,
  certgen, solve, exactmin, two_lit_synth, the SAT solvers on the agent's path, and the agent's own
  programs over 2 cores or 2 GB. Lean builds take one lock and everything else another, one holder per VM
  each. A busy lock waits up to 8 minutes, then answers HEAVY BUSY with nothing run; the agent does light
  work and tries again, and the wait is credited to its clock (at most 60 minutes per unit). Questions that
  do no work (`--which`, `--help`) never wait, and a nested call inside a held lock passes through.
- **Lean first (wrapper):** while a Lean check runs in one worker, the other worker's search is paused and
  then resumed, with the paused time credited. Generators are exempt: their wall-clock deadlines turned a
  pause into a false NO-GO in testing.
- **Value pre-check:** the wrapper's own generator run before a session takes the same search lock, so it
  never competes with the other worker's search.
- **What went wrong on the first evening:** the HEAVY BUSY message named the holder's whole command, and an
  agent waited 20 minutes on the other worker's result file; it now names only the worker, unit, program
  and start time. Waits gave up after 8 minutes a few times in the first hours, mostly behind 15-core
  searches on daisy.
- **Not yet known:** whether two workers settle more units per node than one. We will compare a day of each.

### A no-session worker (wrapper, since 5 Dec)
- **Why:** when the desk deals again after a dry spell, units a generator settles in seconds come in
  bursts, and other fleets take them within minutes. If both workers are in long sessions, nobody on the
  node is polling. A third worker per node that only ever runs the generators keeps taking those units
  while the other two think, for almost no CPU and no model tokens.
- **What:** the same wrapper as a third service, with a flag that forbids sessions, its own hard-linked
  checkout, and a lower CPU priority. It polls, pre-screens and runs the no-session generators like the
  others, and sends what they settle.
- **A unit it cannot settle** goes to a session worker that is idle right now (no session running,
  nothing queued); that worker renews the lease and starts it on its next loop. Only if both are busy does
  it release the unit. Releasing is the last resort because the desk does not deal a unit back to the same
  handle for about an hour, which would also keep it from our session workers.
- **The rest of the tooling counts it:** the host pause command waits for every running worker, the
  status screen labels it as the no-session worker and counts its hand-offs and releases.
- **Known gap:** a session worker can pick up its own unit in the seconds after a hand-off; the handed unit
  then waits unrenewed until that session ends and may lapse. We judged that rare enough to accept.

## 3. Supervision

### Model choice (wrapper, 6 Dec)
- Six workers in parallel spend tokens quickly. One file per VM now names the model for every new session
  (Sonnet, Opus or Fable), read at session start, so the fleet can move to a cheaper model when a usage window
  runs short without a new wrapper, and the supervising and toolsmith sessions keep the larger models.

### Spiral guard (wrapper)
- **Watchdog (acts):** the first time cap the agent writes in its budget file is the unit's one
  clock (45 min if none by minute 20; later lines cannot extend it; 120 min absolute). Ten minutes
  past it, and never while a Lean check is running, the wrapper stops the agent's solver processes
  and leaves a WATCHDOG note; the agent keeps control, writes up what it learned and releases. Only
  if it ignores the note for 15 minutes is the session stopped.
- **Judge (acts on two STOPs in a row):** every 15 minutes after minute 20, a model reads the
  unit's title, the budget file and the agent's recent narration (as quoted, untrusted data) and
  answers CONTINUE or STOP, guided by the question "if this unit were dealt fresh now, would you
  start this search?" On three past cases Opus judged all three right, Sonnet two, Haiku one (Haiku
  took "52 of 72 cubes done" for progress, the same sunk-cost trap as the agent). In shadow mode it
  gave about 60 live verdicts with no stop before a unit that went on to a proof, and one contested
  case. Two prompt lessons: being inside the agent's own time cap is not a reason to continue, and
  another contributor's open PR is not a reason to stop (the desk pays every leased proof that
  passes). It now acts only on a second STOP in a row, never during a Lean check or once a checked
  file exists, and only as the watchdog's first stage does: stop the solvers, leave a note.
- **Grace and banking (since 1 Dec):** once the agent's own release or submit has really ended the
  lease (a renewal answers 410; a submit that is still waiting for its pull request does not count),
  the session has 5 minutes to write its notes, then it and anything it left running are stopped.
  An agent once waited 75 minutes after releasing, polling for another contributor's pull request on
  a twin. The advice now says to bank such a route in a file and finish; banked routes are re-run
  offline with newer generators.
- **An experiment that failed:** we ran the watchdog alert-only for one night to gather data; one
  agent spent 4 hours on a dead family past its cap while the judge said STOP 16 times. The
  watchdog acts again.

### node-status (host)
- A one-screen status per node, safe for `watch`: current unit, recent units and how each ended,
  non-routine events, the agent's last narration lines. Everything from the VM is stripped of
  control characters before printing, so agent text cannot inject terminal escape sequences.
- **A bug (fixed 3 Dec):** "how it ended" searched the whole session log for `pnp-push <unit>`, but the
  wrapper's own opening prompt names that command, so every unit released without a pull request also
  showed "submitted via pnp-push". It now reads only commands the agent actually ran.
- **Heavy lock line (fixed 4 Dec):** it named the lock's holder from a file that only the `heavy`
  launcher writes. The wrapper's own value pre-check takes the lock directly, so the status kept naming a
  search that had ended 19 minutes earlier. It now trusts that file only if a process that really has
  the lock (not one waiting for it) started before the file was written; otherwise it names that process.
- Non-routine events from both workers are one list, newest first, each line labelled with its worker.
- **One screen (4 Dec):** the heavy lock sits on the host line; the 6-hour funnel leaves out parts that are
  zero; sessions under 10 minutes (submitted, released) are counted on the recent-units header rather than
  listed. An idle worker shows how long it has been idle (since its last session or send), whether the node
  is in dry pace, and the desk's last answer, instead of the previous session's narration. Desk restarts
  ("restarted while answering") are routine and not shown.
- **Dealt is not idle (5 Dec):** a worker that has been dealt a unit since its last real work, and is
  handling it with no session (a generator run, a send waiting on the outbox), shows that unit and its
  latest log line instead of "idle". The first version also showed units released at once as busy; a
  release (or a hand-off) now ends a unit like a session or a send does.

### Ledger and peer notes (host)
- The ledger rebuilds a human-readable results file from every session log. Peer notes copy each
  node's outcome notes to the other node read-only every 15 minutes, so an agent sees what the
  other node already tried on a unit, its twin or its family.
- Since 2 Dec the copy is one tar stream per node, checked on the host (allowlisted names, regular
  files only, each file capped and stripped of control characters), and it keeps file times: the
  pre-screen needs to know when the other node released a unit. A full sync takes about 11 seconds.
  The old copy stopped at 500 files, so recent notes had been quietly missing on the other node.

### auto-close and pnp-gh-status (host, since 1 Dec)
- **auto-close:** every 15 minutes, closes (without a comment) our own pull requests whose latest desk
  verdict says the step was withdrawn or was already checked from someone else's file ("no second file
  of it is judged"); every other refusal is left for a person. Verdicts come from several desk bot
  accounts (an intake account and numbered landers), which our first version missed.
- **Since 3 Dec it leaves two cases open:** a pull request anyone reopened, us included (the desk and its
  delegate reopened raced ones and our first version closed them again; the desk then asked us to reopen 18
  ourselves for a re-run), and a leased pull request refused for a race, whether "no second file judged" or
  "proved first by another pull request" (the desk credits a leased proof that passes even when another PR
  merged first).
  A test feeds both cases through a stubbed `gh`.
- **pnp-gh-status:** one screen for all our recent and open pull requests: counts by state (merged,
  landed by the desk, accepted, pending, refused by reason, stood down), acceptance rate, oldest
  pending, the points still pending, and our place on the public board.
- **Placement (6 Dec):** the board line shows our rank, the gap to 25th place (or the lead over 26th), the
  points needed to pass the next score above ours and our lead over the next one below. Merged and landed
  pull requests are one count.
- **Desk summary (5 Dec):** the combined status command now starts with one line from the desk's public
  board: units offerable now by kind, and how many listed units are held back and why (at a holder's cap,
  reserved, held by the desk, waiting on a twin, resting, or with a pull request open), plus open gaps.
  It shows at a glance whether idle workers mean a dry desk or a filter of ours.

### merged-file census (host, since 1 Dec)
- Once a day, every file merged into the proofs repository in the last 24 hours, grouped by FAMILY (file kind,
  the definitions its final theorem names, and its table or input sizes), with our share, the k range of value
  files, the top authors, and an ENGINE fingerprint (a hash of the file's declaration names with digits
  removed, so files built from the same generator or engine text group together whatever their data).
- Desk landings are commits titled "Land N proofs" whose body credits each unit to its author; the census
  reads those, so credit goes to the person and not the landing bot.
- Its first run found what thread-reading had not: one family of about 9,700 merged files in a day with none
  of ours, and that 79 units we had released in a day were then finished by other contributors, 74 of them
  value units (the gap our value generator, and the next one, are for).

## 4. Submission and checks

- **pnp-push (agent):** after `tools/pnp.sh check` passes, hands exactly that file to the host
  through an outbox (with its sha256 and the lease id), waits for the host's answer, then releases
  the lease as submitted. It renews the lease while waiting and never releases if no PR appears.
  A unit the desk reserved for us has no lease: pnp-push hands it over as "reserved" and has
  nothing to renew or release.
- **outbox (host, since 30 Nov):** copies the file out and treats it as untrusted bytes (never
  compiled or evaluated): name shape, at most 512 KiB, sha256, UTF-8, no `sorry`, not already on
  main. It then builds the one-file commit itself, pushes the branch with Liz's credentials and
  opens the upstream PR. Tested end to end on both machines with the host in a dry-run mode before
  going live. Since 1 Dec it is the ONE path to a PR: it also takes requests from a host-side queue,
  sends "reserved" units only if the supervisor has listed the desk's grant (and the desk row does not
  say otherwise; the PR body cites the grant), and replaces the file on one of our open PRs
  ("repush", host queue only) after an intake refusal. One run at a time; a 21-case table test.
- **Slow pushes (fixed 5 Dec):** the outbox repository borrows objects from the upstream mirror (git
  alternates), and git used the mirror's bitmap index for the push, walking the whole fork history to
  send a one-file commit: 4.5 minutes a push, during which other sends queued. Turning bitmaps off for
  the outbox's own pushes took it to 2 seconds. Keep the bitmap for the mirror's serving side only.
- **upstream mirror + git daemon (host, since 30 Nov):** a mirror of upstream `main`, refreshed
  every two minutes and repacked with a bitmap index, served read-only on the VM bridge. The VM's
  `upstream` remote points there; it reaches no GitHub host for git. Since 5 Dec git's automatic
  housekeeping is off in the mirror: it started a second repack beside ours, and the two together were
  killed for memory about 65 times a day on daisy. Stale temporary pack files from killed runs are deleted
  before each repack. Also since 5 Dec the repack runs in its own unit with no time limit: on daisy (ARM) a
  full single-threaded repack outran the fetch service's 30-minute timeout every time, so the fetch only ran
  once per kill, the mirror went 30 minutes stale and the VM's 15-second STOP-notice check timed out. Now the
  fetch runs every 2 minutes whatever the repack is doing, and once a bitmap exists the repack is geometric
  (merges only the small packs).
- **Memory cap on local checks (since 5 Dec):** every Lean build in the VM, the agents' and the wrapper's own,
  is held to the official checker's memory limit (runner RAM minus 3 GB: 12.9 GB on its 16 GB runners).
  Sessions run in a user namespace with no systemd bus, so the cap is a watcher around `lake` and `lean`: the
  build runs in its own process group, whose proportional resident memory (PSS, which counts the mapped
  Mathlib files as the official cgroup does, and counts a page shared by several Lean processes once) is read
  every second; past the cap the group is ended with a MEMORY CAP message. The official runner swaps past its
  cap instead, and a file that only passes by swapping crawls to the time limit, so ours is the stricter rule.
  Tested on L-clb-306: the one-decide file was ended at 12.9 GB after 3 minutes; the split file passed
  untouched in 568 s at 8.1 GB.
- **Time cap on local checks (since 6 Dec):** the same watcher also ends a build of a named `.lean` file once it
  has run 1.5 times that file's official time limit (1,200 s plus 240 s per Outside import, from the checker's
  workflow), counted from when Lean starts rather than from the wait for the build lock, with exit 124 and a
  TIME CAP message. The case that prompted it: our scheduler gives Lean builds priority over searches, and one
  session's 33-minute, 8.6 GB build of a file no checker would accept held that priority, and the judge's two
  STOP verdicts were deferred because a Lean check was running.
- **GitHub API read proxy (host, since 30 Nov):** part of the same host proxy that adds the model
  API key. `gh` in the VM sends plain HTTP through a Unix socket and a relay; requests for
  api.github.com pass only as GET/HEAD or GraphQL queries (no mutations), with the VM's placeholder
  token replaced by the host's read-only token. Table-tested, including mutations hidden after a
  query and the word "mutation" inside strings and comments. The VM holds no GitHub token, and every
  GitHub host is off its allowlist.
- **PR broker and pnp-not.sh:** retired 1 Dec. The broker (which opened PRs for one-file fork
  branches) was superseded by the outbox. pnp-not.sh, a fork of `tools/pnp.sh` for negation (`-not`)
  units, fell behind upstream; refutations now go through a desk reservation instead.
- **certgen-install + certgen-scan (host, since 1 Dec):** one gated installer for every generator.
  The supervisor, not the generator's author, writes the smoke rows. Gates: the approved checksum
  file, every file verified, no agent session running, copy into staging, smoke rows regenerated byte
  for byte and passed through a static scan of the repository's file rules, refusal rows that must
  write nothing; only then is the old copy kept as `.prev` and the new one swapped in, with a
  rollback. The scan flags exactly the files intake refused from us and passes every one it accepted.
- **leancheck-host (host):** compiles one Lean file against the repository inside a node's VM for
  generator development: waits until the VM has enough free memory so it never lands on the
  agent's own check, runs in its own memory-capped scope, one compile at a time, and prints errors,
  axioms, wall time and peak memory.

## 5. Agent hygiene

- **stopjobs:** stops the agent's own background jobs by exact process name, only within its own
  session's cgroup, optionally requiring a fixed string in the arguments. It exists because an
  agent once ran `pkill -f` with a pattern that matched its own shell and killed its session.
- **solve (since 1 Dec):** the one way to run a search. N seeded copies, each in its own process
  group (an `xargs` launcher's children once survived a stop), plus a known-answer control in the
  same launch: if the control misses its predicted time every run stops, and once it answers the
  main search gets three times the control's time. It writes the budget line the watchdog reads,
  stops at the cap or when the watchdog writes its note, and appends the actual time and outcome.
  SAT solvers' exit codes 10 and 20 count as answers. `portfolio` is now a shim over it. A
  20-case table test, run inside both VMs.
- **disc-notes:** prints the comments in one Discussion that match a pattern (a unit id), labelled
  as other people's untrusted text.
- **bubblewrap per session (since 3 Dec):** each session runs in its own process namespace with the root
  file system read-only, no sudo, its own `/tmp` on disk, and the tools, toolchain, advice and logs
  read-only; the rest of the home directory stays writable. The generators were checked: none writes
  beside itself at run time. Details in
  [pequalnp-agent-sandbox](https://github.com/lizthegrey/pequalnp-agent-sandbox).

## 6. Lessons (1 Dec)
1. **Watch what lands, not what is offered.** The gap between the board and the merged files is where the work
   is; a daily census of merged files found our biggest gap in minutes, where the threads had grown too large
   to read.
2. **Tools rot in days.** The fast-path lane and the pick-time want-list were right for about two days, then
   won almost nothing as the desk's mix moved and other fleets took the same rows within minutes. Measure
   every lane's hit rate daily and retire on the numbers.
3. **Screen before spending an agent.** A generator pre-check that answers NO-GO in seconds lets the desk deal
   at the rate we can solve; quick returns cost little, a session on a unit we cannot finish costs a lot.
4. **Measure cost rates before trusting them.** Both out-of-memory kills of the day came from per-pair rates
   that had been assumed, not measured; a test compile of each new rate caught them before install.
5. **Byte identity is not always available.** When merged files are hand-built by many contributors, the
   honest gate is "the same value as the merged file for the same table", plus our own compiles.
6. **A full disk looks like something else.** Ours surfaced as a maintainer STOP: the desk script's stop exit
   code is also Python's code for a failed output flush. A full upstream checkout was growing several GB a
   day; we now show disk use in status, stop taking units under 3 GB free, and deleted stale clones.

## 7. Lessons (2 Dec)

1. **Once an outcome is known, stop paying to learn it again.** About one unit in eight dealt to a node
   matched an answer we already had: a dead family, the refute half of a pair someone else had proved, or a
   repeat. The wrapper now releases those without a session (section 2). A repeat gets a session again only
   when the generator it routes to has changed.
2. **A lease can win.** A unit dealt to us after another contributor's PR for it had been accepted merged
   from our leased PR 10 minutes after we sent it; the earlier, unleased PR stayed open. The desk's rule,
   that a PR opened with no lease on a leased unit waits for the lease to end, appears to be live.
3. **Report dealing problems with timestamps.** We were dealt units hours after other PRs for them were
   open, and three times another PR opened after our lease began and merged first. We sent the desk exact
   UTC times (grant, our PR, the other PR) and no lease ids; that is what they asked for.
4. **Silent caps hide data.** Our peer-notes copy stopped at 500 files without saying so; newer notes never
   reached the other node. Check that a copy's count is not a round number.

## 8. Lessons (3 Dec)

1. **A lease wins, again, and losing a race is credited.** For L-meta-130722 the desk merged our leased pull
   request and closed an unleased one for the same unit that the check had accepted earlier. The desk also
   said that leased proofs the check accepted, but whose pull request closed because another merged first,
   are credited after a lease check and need not be reopened.
2. **Your own automation can undo the desk.** Our auto-close re-closed pull requests the desk had reopened.
   Before closing anything automatically, check who last changed its state.
3. **Cap the families no tool covers.** An agent spent 55 minutes and 7.5 CPU-hours of SAT and annealing on
   a six-input "at most 13 gates, at most one NOT gate" unit (L-meta-133972) that no generator supports,
   until the watchdog stopped it; by our rough count that family gave 3 pull requests from about 138 units in two days. The advice
   now gives such units 10 minutes, then a release with whatever bound was found, and the route banked.
4. **Status text can lie by quoting the prompt.** Matching a command name anywhere in a session log matches
   the instructions too; match only the commands the agent ran.
5. **Measure the slow node separately.** A timeout tuned on one machine silently turned every miss on the
   other into an uncacheable timeout.
6. **Two workers need locks the agents cannot see past.** A message that names the other worker's job in full
   gets acted on as if it were the reader's own; say whose it is and no more.
7. **Every wait loop needs a way out.** Loops that watch only for a result file never see the guard's note; two
   sessions idled for 12 minutes on daisy that way. The advice now requires the note in every loop.
8. **Check every Discussion before asking the desk.** We nudged the desk on a question it had already answered
   in another contributor's thread. Units we wanted reserved turned out to be in another contributor's earlier
   request; its reservation had lapsed, so we asked in that same thread rather than beside it.

## 9. Lessons (4 Dec)

1. **Test a new setting the way it runs.** Moving the desk gap into a file, we read it without handling the
   file being absent; under the wrapper's strict shell mode that killed the reader, the gap came out empty and
   the workers polled with no gap until the file was created. The tests had not run in that mode. They do
   now, and an unreadable gap falls back to the default instead of to zero.
2. **A "lost lease" may be a finished unit.** Lease-gone (410) lines that looked like lost work were units
   whose own session had already submitted or released them; the wrapper now files those as done.
3. **Check the repository before blaming your sync.** A batch of units imported a module missing from the
   repository's main branch. It was not our mirror: no pending pull request had it either, the desk withdrew
   the batch, and the pre-screen now releases any unit that imports a module main does not have.
4. **One big query is one big failure.** A status lookup sent one search per open pull request in a single
   request and failed (HTTP 502) twice in a row; it now sends them in batches of 40, retries each once, and
   falls back to the last good answer for a batch that still fails.
5. **When the desk is the limit, spend requests well.** Most requests went on units released at once. Pacing
   by what the last answer said (fast while dealing, slow when dry) did more than adding workers would have.

## 10. Lessons (5 Dec)

1. **A kernel check can run out of memory well inside its time limit.** L-clb-306 was one `decide +kernel`
   over a sum of 25^4 terms. It failed on the official runner twice, which we first read as a timeout; run
   locally it was killed at 17 GB after 8 minutes. Splitting it into 25 `decide +kernel` lemmas, one per value
   of the outer variable, joined by `fin_cases` and `Finset.sum_congr`, checks in 564 s at 8.1 GB peak: the
   kernel frees memory between declarations. A faster or smaller proof goes up as a new commit on the same
   pull request. Our local checks now enforce the official memory limit (section 4), so such a file is
   caught here before it is sent.
2. **"Rejected (statement)" can be the desk's statement.** L-clb-322's statement, copied verbatim from the
   desk, used a pattern-matching lambda (`fun (t, u) => ...`), which Lean compiles to an auxiliary `match`
   definition that the statement checker refuses. No proof file could pass. We reported it and the desk
   restated the unit (as L-clb-396) and earmarked it for us. When a refusal names the statement, compare
   your statement with the desk row before rewriting the proof.
3. **Housekeeping you did not schedule still runs.** Git's automatic gc and maintenance ran inside a mirror
   we repack ourselves; turn automatic housekeeping off anywhere a script owns repacking.
4. **Mixed architectures, one upgrade.** Our nodes are x86-64 and ARM64. Upgrading the agent CLI in both
   VMs, we fetched each platform's binary, checked it against the release manifest's checksum for that
   platform, copied it in, and switched the link last, keeping the old versions for rollback. Generators
   with a native core need a build per architecture; ours that ship one for x86-64 only stay off the ARM node.
5. **A time limit on a job that feeds a safety check is a safety bug.** The mirror's timeout killed its own
   repack every 30 minutes; the visible symptom was a status line reading "desk: note", which was the VM
   failing to read the STOP notice. Status screens should name that failure, not truncate it.
6. **Give the host back cleanly.** One node is also a person's desktop. A host command now pauses a node:
   no new units, the current ones finish (sessions keep their time to write notes), every unit still held
   is released, host timers stop and the VM shuts down; resume reverses it. Without the release step the
   held leases would sit until they expired.

## 11. Lessons (6 Dec)

1. **Priority needs a ceiling.** Giving Lean builds priority over searches was right until one build ran far
   longer than any checker allows; then the priority, and the guard's deference to it, protected waste. A
   resource rule that defers to a job should also bound that job by the limit that decides its value.
2. **A refutation with no row to go to is worth nothing.** 24 sessions in a day ended "no twin", some after
   compiling a Lean refutation of a row that has no posted opposite. The advice now says to release with the
   exhaustive evidence instead.
3. **Length is a cost.** The agents' instructions had grown by accretion to 306 lines, read in full by every
   session. Removing dated evidence, rules the wrapper enforces itself and families the desk no longer deals
   brought it to 172 lines with no live rule lost. Check what is actually dealt before keeping a section.
4. **Sessions show you where generators pay.** Counting session minutes by title family for one day pointed at
   the next three tools (ring graphs, fold negations, two-walker rows); the families where sessions always
   succeeded mechanically were the best targets, since the method was already settled.
5. **A held row can still be ours.** When nothing on the board is offerable, a row another agent holds can be
   leased with `next --proof-of` once we hold a checked proof, so a generator can run on held rows offline and
   only the proved ones are leased. The desk also leases a refutation row whose original is still open; check
   both before sending.
6. **Supervision scripts have their own traps.** A side checkout made sparse to hide unrelated files had its
   tools deleted by the next branch switch; a background job in a non-interactive shell reads standard input
   from /dev/null, so a piped file arrived empty; and a kill by pattern matched the killing shell's own command
   line. Kill by PID after reading its command line, and copy input in a separate step.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): public domain, mostly agent-written.
