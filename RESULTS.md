# C9.3 verification results

**16 December 2026 · C9.3 · serial execution, Windows x64, CPython 3.12.14, NumPy 2.3.5, assertions enabled**

## What was rerun

The new extraction was built from the supplied C9.2 archive. Arithmetic was run one job at a time with numerical thread counts set to one. [ROUTE.tsv](C9.3-ROUTE.tsv) separates the old evidence category and the current command status. The current count is **71 complete direct invocations out of 285**, plus 25 recorded checks outside those identifiers. Each complete direct run uses its specified working directory, arguments and script with assertions enabled. The outer runner has separate extraction tests. `evidence/new/runs.jsonl` contains the executable details, exit status, time and digest of the saved stdout per run. Some legacy runners use a sequence of child interpreters. No two numerical jobs were run concurrently.

| Stage | Complete direct calls | Ordinals rerun in full | Remaining top-level commands |
|---|---:|---|---|
| quick | 4 | 1–4 | — |
| old | 25 | 1–4, 8–14, 18–30, 35 | 5–7, 15–17, 31–34, 36–46 |
| branches | 36 | 1–3, 5–13, 16–30, 32–35, 41, 43–46 | 4, 14–15, 31, 36–40, 42 |
| curves | 2 | 1, 6 | 2–5 |
| ordinary | 3 | 1–3 | — |
| parent | 0 | — | 1–130 |
| trees | 0 | — | 1–34 |
| joins | 1 | 2 | 1, 3–4 |
| audit | 0 | — | 1–12 |

Of the 57 entries open at the C9.2 cutoff, 56 ran as full commands. The remaining one, branches 4, completed by the five disjoint batches below. It keeps its separate batch status. The 214 commands without complete new direct invocations include alternatives and the original point runners, some with new component checks. The table does not equate them with unresolved mathematical claims.

## Parent and boundary tests

* Old 12 and branches 1 regenerated the two majority annuli. The 254 and 1,022 price intervals have positive lower bounds of 2573707257673 and 1069329260480 respectively in units of 10 to the power −18. Their spatial counts are 288,776 and 322,736.
* The initial branches 4 run stopped at 55 seconds. Its incomplete output was discarded from the evidence. In Critical9/Critical8/five8 use `python -B outer.py space 225 1001` and `python -B outer.py price L H` with (L,H) equal to (225,487), (487,525), (525,600) and (600,992). Each batch selects starting grid indices by a half-open test, while each mathematical interval is closed. `checks/receipts.py` checks all 35 support nodes and 34 consecutive pairs against the input and the archived numerical fields. This gives 407,178 spatial leaves and 1,406 price intervals. The minimum lower numerator is 101363281055267 at scale 10 to the power 20.
* The 7, 9, 11 and 13 bit gates, the weighted threshold rows and their support links were checked. Old 27 checked 16 SimpleG and 57 TightG boxes. Old 28 and 29 checked the 24 and 14 Verified rows with 4,618 and 2,170 leaves. The first attempt at old 30 stopped after 19 rows at its 60-second cap. A complete new invocation then processed all 34 rows. Old 23–26 outputs match ends, ga, gaext and half records. The 35 required double rows and 590 uses of Verified inputs are linked separately.
* Branches 24–30 recomputed 22+16+2 barriers. Their least .75 height is .003900520. The node values on the two high boxes at .75 are .003900520 and .003918270, compared with .003745321 and .003765546 at .77. The five real affine sweeps started at .425 and met the required right endpoint. The regression test also rejected 4501, 5000, a short right endpoint, zero slack and negative slack.
* The eight Max points listed in MAX.tsv and 511-7500 were rerun directly with their actual thresholds and ceilings, including the exterior row 50 contribution. Their 970,560 leaves were reconciled with the archived counts. This is partial coverage of old 45, which also has additional points, repricing and curvature work.

## Anchor computations

* All 164 joint plane sets were evaluated from the integer points. [FOLD.tsv](C9.3-FOLD.tsv) records the raw dot product, maximizing row, Gaussian cost, affine summands, final integers and exterior minima for each key. Its regeneration is a distinct computation from a point command. It shares the family plane generator, Gaussian routine and exterior coefficient construction. It checked 984 rays and the full reduced multiplier vector against the original reducer.
* `checks/spectra.py` uses no family code. It verifies the rounded pair from these summands, 5,904 finite blocks, 8,784 explicit tail levels and 328 limiting parities. Journal costs serve as proposed budgets. The proof that each analytic row dominates its target is still needed.
* Three complete compact traversals, Blade/by612, Six/p660 and Forge/h3m, covered 109,862, 108,147 and 108,604 leaves. They checked all control arrays and recomputed each minimizing control with scalar integer arithmetic. These partial views of trees 12, parent 5 and trees 29 are recorded as extra checks. The geometry and the 326,613 leaves are not credited as three original point commands.
* `checks/transfer.py` recomputes the 25 short tests, the preceding four chains, three ordinary bridges and all 92 primary directions with exact rational integrals. The tightest earlier excess is 4003 units of 10 to the power −12 at Six/p660. The final minimum is 1165183 such units at Blade/by612. The final overlap is .00025. In a sensitivity test substituting the acceptance ceiling for the rounded total lost strictness of the computed upper-cost test in 84 directions. This is not a violation of the stated comparison.

## What remains conditional

The other 113 selected compact trees (12,251,391 accepted leaves) rely on the original implementation record. The 48 unselected points are outside the chosen cover. For the older spatial tables and derivative families see the non-rerun ordinals above, especially the remaining parent calculations in old and branches. A positive receipt or input digest does not prove a support inequality. The analytic derivations of the plane bounds, fixed-width integer limits and range hypotheses must be checked with their implementations. A complete fresh 285-command replay and a wholly separate implementation of the compact polynomial construction are not claimed. No missing essential file or failed mathematical assertion was found in the exercised path.

## Reproducibility

The local inventory uses SHA-256 for identity. It is unsigned. `evidence/C92-inventory.txt` is the previous package inventory for provenance, not a current manifest. The fresh record is `evidence/new`. `checks/route.py` verifies command ordering and relative paths, hashes the new records and compares all previous files still present. `RECORD.md` refers exclusively to C9.2. See [README.md](README.md) for commands and [DEPENDENCIES.md](DEPENDENCIES.md) for the proof order.
