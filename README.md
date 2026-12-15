# The sharp upper exponent for one-sided noise stability on the Boolean cube

**Fangge Cui · C9.5 · 16 December 2026 · Computer-assisted proof**

[Paper](Cui-Upper-C9.5.pdf) · [TeX](Cui-Upper-C9.5.tex) · [Supplement](Cui-C9.5-supplement.zip) · [Changes](CHANGES-C9.5.md) · [Verification results](RESULTS.md) · [Dependencies](DEPENDENCIES.md)

Three-bit majority ties a coordinate at the isolated contact of order 9.861349946653404739… and beats it at the same correlation at every larger order. Section 2 establishes the upper bound. Theorem 1.1 establishes the matching inequality in every finite dimension and classifies equality. The proof uses the finite calculations specified in Section 8 and the supplement.

## What changed

The paper now includes the directed rounding for the outer majority supports, the adjacent-level tail estimate, the two-anchor cost on [.425,.45], and the parameter changes used in earlier prices. Section 8 gives the proof dependencies and the starting values for the ordinary comparisons. Appendix F distinguishes the spectral cap from the phase cap. See the [manuscript differences](C9.5-manuscript.diff).

The supplement adds 13 checks in `review/`. They include a reconstruction of the majority contact and all 229 directed applications, scalar and slice identities, separate tests of the repriced spectra and continuous derivative bounds. The underlying certificate files and the previously recorded calculations remain unchanged.

## Reading the evidence

| Register | Use |
|---|---|
| [Coverage](C9.5-COVERAGE.tsv) | Disjoint statuses of all 285 commands, including 71 earlier and 32 subsequent direct runs. |
| [Proof route](C9.5-ROUTE.tsv) | Dependencies and historical C9.3 run columns. |
| [Point selection](C9.5-USE.tsv) | 116 selected points and 48 alternatives. The compactRun column is historical. |
| [Compact traversals](C9.5-COMPACT.tsv) | 12,992 initial intervals and 12,578,004 leaves. The source `local` means the follow-up check on C9.3. |
| [Joint prices](C9.5-FOLD.tsv) | Raw components, integer updates and exterior minima for 164 indexed points. |
| [Final cover](C9.5-ARCS.tsv) | 46 intervals with two directions each. |

## First replay

Extract the complete supplement into a **separate, short directory**. Work in its `C9.5` subdirectory. The reference environment uses Windows x64, CPython 3.12.14 and NumPy 2.3.5. Use one job at a time, assertions enabled and UTF-8 mode. Write logs outside the extraction. The first checks use the standard library.

~~~powershell
$env:PYTHONUTF8 = "1"
Remove-Item Env:PYTHONOPTIMIZE -ErrorAction SilentlyContinue
python -B verify.py index
python -B checks/coverage.py
python -B checks/spectra.py
python -B checks/minors.py
python -B checks/transfer.py
~~~

The internal README gives full numerical replay instructions, including `python -B checks/selected.py ../compact --all` for a resumable traversal of all selected trees. The coverage check reads the traversal records. The [clean-extraction test](C9.5-clean-replay.txt) includes two new full compact traversals as a packaging check. The [results](RESULTS.md) give the provenance of the other runs.

The outer PDF, TeX and six TSV files match the corresponding files inside the supplement. The outer guides use links suitable for this directory. [SHA-256 checksums](C9.5-SHA256SUMS.txt) cover the other files here. The extracted supplement has its own SHA256SUMS. These are integrity checks. The package is unsigned.
