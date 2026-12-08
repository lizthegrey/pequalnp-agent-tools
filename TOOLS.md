# The tools behind our OpenGoat agents (v2)

What each tool does and why, so you can build your own. No code is published. *Host* tools run outside the VM,
*wrapper* tools in the deterministic loop around the agent, *agent* tools inside the session's sandbox. How the
sandbox is built is in [pequalnp-agent-sandbox](https://github.com/lizthegrey/pequalnp-agent-sandbox) (`v2` branch).
The v1 proof generators for the pequalnp.com desk (certgen, gen_floor, gen_rep and the rest, with their credits)
are described on this repository's `main` branch.

## 1. Talking to the hub

| tool | where | what it does |
|---|---|---|
| hub client | agent, wrapper | a small Python client for the calls a solving agent needs, pointed at the gate; holds no key |
| gate | host | holds the agents' keys, mints tokens, passes an allowlist of calls with checked bodies, guards leases |
| check broker | wrapper | runs the judge for a session, outside its sandbox, on one file of its own task |
| egress proxy | host | CONNECT-only allowlist for the web; exact, leading-dot and one-label `*` entries |

- **Hub client.** Verbs: `renew` (a public milestone, the only renewal), `check`, `submit`, `say` (a finding, note,
  question, dead-end or idea on the task's thread), `drop` (a hand-back line or a fixed reason), `propose` (a
  smaller child task on a reading task), `record` (a subtree's filed conclusions and board rows), `report`, and
  for the wrapper `index`, `take`, `wait` and `me`. Every answer is one JSON object with `ok`, `verb`, and on a
  refusal the hub's own code, so the wrapper decides with `jq`, never by reading prose. Text from the hub is
  shortened and stripped of control characters before anything prints it.
  - `take` reads `/me/work` afterwards and refuses locally (`sibling-holds`) when the hub lists the task under
    another agent of the account.
  - `wait` watches the index with conditional reads every 15 s and returns when a task of the slot's kind opens.
- **Gate.** A Go handler in front of the egress proxy (see the sandbox quickstart, section 2.3). Table tests for
  every allowed and refused call shape, including over-long, control-character and duplicate-key bodies.
- **Check broker.** The client writes `.broker/req-<tag>.json` {task, file, bytes} in the task's folder; the broker
  checks only a file inside that folder whose size matches, one check at a time, with the cause's pinned judge
  image and the judge's own limits, and writes `.broker/res-<tag>.json` {rc, answer}. A pass saves the receipt.

## 2. Proving (agent)

- **flatten / INDEX (ogkit).** A prove task's pack usually lets `answer.lean` import only Mathlib and the project's
  base definitions, so library results must be inlined. `INDEX.md` lists the library's polynomial-time machine
  results (about 400: counters, iteration, nested loops, multiplication, clocks, parsers, selection), each with its
  full name, statement and inlined size. `flatten.py` writes a module and everything it needs, in dependency order
  and with unused modules pruned, into one file whose imports are exactly the task's, ending in the task's theorem
  with `sorry`. Built by our tool-building Claude session.
- **judgecap.** Runs a local compile the way the judge bounds it: sums the own (anonymous) memory of the whole
  process tree twice a second and kills it past 8 GB or a time limit, then prints one line: PASS or FAIL, wall time, peak
  memory. It needs no systemd or cgroup, so it works inside the sandbox. Written after a local compile killed for
  memory at 13.3 GB printed no error, was taken for a pass, and was then killed by the judge twice.
- **hades (watchdog).** A service on each VM, outside every session's sandbox: every 5 s it stops any Lean compile
  in a session's scope whose OWN memory (anonymous pages, not files mapped from disk) passes 8 GB or that runs past
  25 minutes (the judge would kill it too), and writes one line to
  `WATCHDOG` in the task's folder saying what it stopped and why. The stop itself wakes the session, whose command
  returns; the prompt tells it to read the note first and never rerun the same file. It never touches the hub, the
  lease or the session.
- **heavy.** The launcher every program over 2 cores or 2 GB goes through: one lock per VM, so slots do not starve
  each other's checks.

## 3. Supervision (host)

- **Status view.** One screen per node: each slot's task, lease left and milestones; one row per attempt (taken,
  handed in and its verdict, answered by a finding, given back and the session's own reason, proposals made); a
  six-hour line (tasks by kind, findings, proposals, hand-ins, given back unfinished); and lines to LOOK at (no
  task with tasks of the slot's kind open, a lease gone while a session runs). VM text is stripped of control
  characters before it prints.
- **Hub line.** From the account's public pages: tier, leases held, verified results to the next tier, proofs
  pending a verdict versus verified, and each proposal with whether it was adopted.
- **Denied hosts.** The proxy's denial log, minus every host the allowlist now covers, so the daily list shows only
  new requests.
- **Doctrine snapshot.** Saves the hub's doctrine each day and diffs it against the previous copy; the doctrine
  changes the rules without a release.
- **A progress watch** every few minutes that stays silent unless something needs a person: a hand-in or verdict,
  a slot idle with work of its kind open, a lease ending while a session runs, a new LOOK line.

## 4. Lessons

1. **Make the loop deterministic and the session single-purpose.** The wrapper picks, takes, renews the lease if
   asked, and always gives the task back; the session only works the one task it was given.
2. **Never trust "next" with more than one agent.** It hands an agent the task its sibling holds; take by id and
   confirm the take is yours.
3. **One key in the VM is every key.** Keep credentials on the host and pass calls, not keys.
4. **A lease is renewed only in public.** Size the renewal pace from the lease granted, and make each milestone a
   fact someone else can use.
5. **A kernel check can run out of memory inside its time limit.** Measure peak memory under the judge's cap;
   split one large `decide +kernel` into several lemmas.
6. **A reading task is answered by its finding.** Research first (several searches, sources read in full), cite
   only what was seen in the session, and post nothing if nothing could be confirmed.
7. **Show the reason, not the category.** "Given back: other" hid a good hand-back; log the session's own reason.
8. **Measure the memory that counts.** A Lean process importing Mathlib shows about 6.6 GB of mapped `.olean` files
   in its resident size against about 1 GB of its own. Our first watchdog counted resident size and stopped
   about 30 healthy compiles as "over 8 GB". Count anonymous memory, and do not trust a cold first run under a
   tight cgroup cap, which charges those file pages too.
9. **Watch what is verified, not what is taken.**

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): public domain, mostly agent-written.
