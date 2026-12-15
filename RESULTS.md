# C9.5 verification record

*Paths to scripts and evidence refer to the extracted [supplement](Cui-C9.5-supplement.zip).*

**16 December 2026 · Windows x64 · CPython 3.12.14 · NumPy 2.3.5**

Section 2 gives the upper bound. The matching bound and equality classification in Theorem 1.1 use the finite tests recorded here. The article supplies the analytic reductions and the application of the tests. The argument and the range of every inequality are given in the paper and [dependency guide](DEPENDENCIES.md).

## What the counts mean

[Coverage](C9.5-COVERAGE.tsv) assigns exactly one status to each of the 285 original identifiers. An identifier may include several child programs. Some complete commands also test other paths. The C9.2 cutoff record (`RECORD.md`) remains historical.

| Status | Count | Evidence |
|---|---:|---|
| `C93-direct` | 71 | Direct runs in the C9.3 register (`evidence/new/runs.jsonl`). There are also 25 additional records outside these identifiers. |
| `local-direct` | 32 | Direct commands run in a clean extraction of C9.3. The follow-up ledger (`evidence/followup/runs.jsonl`) includes these calls. |
| `C93-batches` | 1 | Five disjoint batches of branches 4, covering the full input grid. |
| `selected-components` | 116 | Compact traversal, joint and exterior checks, corrected spectral budgets and the relevant transfer. The original point wrappers were not invoked afresh as a group. |
| `unselected` | 48 | Other R8 point commands. Their compact trees lie outside the selected joins. |
| `outside` | 17 | Curves 2–5, joins 3 and audit 1–12. No complete new calls credited. |

The 32 further direct calls are old 5–7, 15–17, 31–34 and 36–46, branches 14–15, 31, 36–40 and 42, and joins 1 and 4. Together the records cover all 46 old identifiers, 45 direct branches and the remaining batched calculation. The other direct calls are quick 1–4, curves 1 and 6, ordinary 1–3 and joins 1, 2 and 4. Joins 1 and 4 use earlier prices on some paths. A successful assembly requires the parent inequalities separately.

## Compact spatial tests

| Evidence | Keys | Initial intervals | Nodes | Accepted leaves |
|---|---:|---:|---:|---:|
| C9.3, Blade/by612, Six/p660, Forge/h3m | 3 | 336 | 330,330 | 326,613 |
| Subsequent unrestricted traversals on C9.3 | 113 | 12,656 | 12,340,366 | 12,251,391 |
| Selected keys | **116** | **12,992** | **12,670,696** | **12,578,004** |

The selected set comprises 57 earlier keys in C.3, 25 in C.4 and 34 in Sections 6 and H. Every initial interval starts with 961 roots. For every cut, twice the leaf count less the node count equals 961. The greatest depth is 29 at Blade/ax595. At 47 keys the minimum equals the integer threshold, which is allowed. See the [per-key minima](C9.5-COMPACT.tsv) and cut records (`evidence/followup/cuts.tsv`). The latter include lower and upper endpoints, counts, depth, raw minimum, threshold and traversal digest. The original journals give cumulative counts and depths. Digests of the minimizing controls belong to the later traversal.

Each traversal shares the original coefficient and control routines. A scalar integer calculation repeats a minimizing entry on every accepted leaf. The separate polynomial check (`checks/audit_space.py`) checked 85,683 controls on 39 sample boxes from 13 families. The support check (`checks/audit_support.py`) checked 5,084 initial posterior intervals and 656 deep intervals. The sample does not give a second complete traversal of the trees.

## Corrected arithmetic and exterior tests

The C9.3 auxiliary `checks/spectra.py` returned an integer zero for an edge below layer two. Division by two introduced floating-point values in the first two layers. The diagnostic (`checks/regression.py`) executes both versions and compares the six matrix entries and determinant in each block. The layer-two determinant differed from its exact value at all 164 points. No sign decision changed. C9.3 spectral success messages are retained only as historical evidence. The original point kernels are unchanged.

The patch (`evidence/spectra.patch`) returns rational zero and asserts the types of all six entries. The corrected test (`checks/spectra.py`) passed 5,904 finite blocks, 8,784 explicit tail layers and 328 limiting parity representatives. The integer calculation (`checks/minors.py`) checks division types and clears a common positive denominator in each block. It tests 41,328 principal minors with a different determinant expansion and the same matrix construction. The rounded costs and the input points are unchanged.

The C9.3 [FOLD table](C9.5-FOLD.tsv) records all 164 joint prices. The follow-up regenerated 198,548 planes and 696 rays for the 116 selected keys. See the selected budgets (`evidence/followup/charges.tsv`). The C9.4 joint calculation (`checks/audit_joint.py`) builds an alternative sufficient bound, sharing the phase definitions. It tested 126,745 nodes with 11,179 row-74 crossings and 976 cap crossings over all 164 keys. Every bound was at most the recorded raw price. The separate exterior calculation matched all 10,824 polynomial coefficients on 984 rays. The revision ledger (`evidence/revision/runs.jsonl`) gives the commands, times and log hashes for these and the spectral tests. The diagnostic is separate from the proof checks.

## Parents and transfer

* The five-bit outer calculation covers 35 spatial nodes and 34 consecutive price pairs with 407,178 leaves and 1,406 price intervals. The minimum lower numerator is 101363281055267 in units of 10^−20. The five batches (`evidence/followup/five.tsv`) select the starting grid indices by a half-open test. The mathematical intervals are closed.
* The forty middle barriers have minimum height .003900520 at .75. Use the interior height at .75 even when the last node is at .77. The five affine sweeps start at .425 and reach .56. They supply a stationary exclusion. They give no ordinary starting price at .56.
* Old 31 supplies the seven low stationary parents. The adjoining .425–.4375 argument uses a lower bound of −.023 at .450. The 25 subintervals have minimum separation 2906600/125419 in the comparison of the two bounds for the second derivative. Branches 39 tests tolerances over [.225,.715]. Branches 40 uses the fixed coefficient .61 over [.90,.97], with 16 tables, 21,187 leaves and eight pricing intervals.
* The seven R6 runners (`evidence/followup/R6.tsv`) account for 70 entries and 7,563,217 leaves. The freeze calculations (`evidence/followup/freeze.tsv`) use 48 distinct R6 points 264 times. The Max run has 20 entries, with 18 at correlations of at least .750. The earlier nine separate Max calculations overlap this run. Their leaves are counted only in their own records.
* The primary transfer uses curves 1 and 6. Continuous derivative estimates and discrete anchor error allowances have different domains. The transfer (`checks/transfer.py`) checks the 25 short tests, four earlier chains, three ordinary bridges and the 46 final intervals, with two directions per interval and 24 extensions. The smallest earlier slack rounded down is 4003 × 10^−12 at Six/p660. The final minimum is 1165183 × 10^−12 at Blade/by612 and the minimum overlap is .00025. The sensitivity test (`evidence/followup/transfer.tsv`) loses strictness in 84 final directions if the ceiling replaces the actual sum rounded upward once. These slacks refer to the contradiction at a proposed minimum.
* The closed rectangles (`evidence/followup/cover.tsv`) check 157 pieces under the stated head bounds, prefix restrictions and comparison hypotheses. The representative remains fixed across each continuation.

## Provenance and limits

The baseline is C9.3 commit `a1379510bddfd964847cba586be3f1d978878d2e`. The source ZIP SHA-256 is `3b8ca7703575ae50d87b33366faec1dba1408c0d8eb0dcf77a58409dff746172`. Its inner manifest (`evidence/C93-inventory.txt`) has SHA-256 `0387997f1cf2c8fd22c15fb714935556d21f6d75ade234d75adaffb93d26588b`. All 1,797 files under `Critical9`, the 102 earlier evidence files and the original command list are byte-identical to C9.3.

The 183 serial follow-up jobs comprise 113 compact runs, 29 plane batches, 32 direct calls, seven component checks and two index checks. The follow-up export uses `python` for the interpreter path. The nine filenames in the old17 output are relative to its working directory, with the original output digest in `source_sha256`. The public digest is for the exported file. All other follow-up logs preserve the recorded bytes. The `manifest` field identifies the original C9.3 extraction. The follow-up `check_spectra` used C9.3 and is superseded by the C9.4 spectral checks.

See the [instructions](README.md) for a clean replay. The package manifest is unsigned. The records cover specific numerical assertions. Their mathematical interpretation, the analytic estimates, the validity of the implementations on their stated ranges and the parent implications remain essential. A complete fresh run of all 285 commands and a wholly separate full compact implementation are outside this record.

## Further checks of the proof

The additional programs under `review/` are listed in `review/README.md`. The results below refer to the selected parameter domains.

* Summing the core kernel reproduces the three-bit and five-bit posterior polynomials at 53 and 35 nodes. Direct closure under the five-bit moves gives 32 nonempty upper sets. At total source mass 1 and 8/5 the profile counts are 32 and 62.
* Separate calculations check 17 mixed spectral tables in A and B and three further spectra for C. At .425 and .45 the net lower bounds rounded down to nine decimals are .155038871 and −.022727255. Both are needed for the 25-subinterval contradiction in Appendix A. The explicit short tests in C.4 have minimum slack 521/600000.
* The three earlier low-weight programs account for 264 price calls. The two lift families and the small-weight comparison account for another 74. The 338 input records reduce to 299 distinct vectors with labels. Reconstructing the quadratic forms gives 16,603 finite checks, 36,119 explicit tail layers and 598 limiting representatives. This verification uses the projected weight for the nonconstant norm of the product with the linear part.
* There are six strips with direct right data at .75 and thirty that begin at .80. The latter use 50 preliminary steps each in the 630 table. All 36 then use the 7,000 steps reported by the strip program. The 640 table ends at .75.
* The sign and power checks cover 51 polynomial derivative rows and the separate real-power bounds. The three collections of directed estimates contain 112, 25 and 92 applications. The alternatives in the registers are retained for comparison.
* A division in the historical `old` 36 calculation produces 16 binary floating-point values. On these inputs all are exactly representable integers with absolute value at most 129,024,000,000. Replacing the division by rational arithmetic reproduces the output. The use of the resulting curvature bounds still requires the appropriate independent anchors.

All these checks use the same underlying certificate data. The full selected compact traversals remain those described above. The separate clean-extraction record lists the commands executed on this edition and the hashes of their output.

