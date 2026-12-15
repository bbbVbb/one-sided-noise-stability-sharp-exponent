# The sharp upper exponent for one-sided noise stability on the Boolean cube

**Fangge Cui · C9.4 · 16 December 2026 · Revised preprint for review**

[Paper](Cui-Upper-C9.4.pdf) · [TeX](Cui-Upper-C9.4.tex) · [Supplement](Cui-C9.4-supplement.zip) · [Changes](CHANGES-C9.4.md) · [Verification results](RESULTS.md) · [Dependencies](DEPENDENCIES.md)

Three-bit majority ties a coordinate at the isolated contact of order 9.861349946653404739… and beats it at the same correlation at every larger order. Section 2 establishes the upper bound. The matching all-dimensional bound and the classification of maximizers remain conditional on the certificate inequalities in Theorem 1.1.

## What changed

Section 8 gives the full record for the 116 selected compact spatial trees and a worked example at Blade/by612. Appendices A, E and F clarify the roles of the interval tests, the spatial supports, the joint maximization and the tail. The auxiliary matrix checker now uses rational zero throughout the edge calculation. An integer check tests 41,328 principal minors. The original point inputs and prices are unchanged. See the [manuscript differences](C9.4-manuscript.diff) and [spectral patch](C9.4-spectra.patch).

## Reading the evidence

| Register | Use |
|---|---|
| [Coverage](C9.4-COVERAGE.tsv) | Disjoint statuses of all 285 commands, including 71 earlier and 32 subsequent direct runs. |
| [Proof route](C9.4-ROUTE.tsv) | Dependencies and historical C9.3 run columns. |
| [Point selection](C9.4-USE.tsv) | 116 selected points and 48 alternatives. The compactRun column is historical. |
| [Compact traversals](C9.4-COMPACT.tsv) | 12,992 initial intervals and 12,578,004 leaves. The source `local` means the follow-up check on C9.3. |
| [Joint prices](C9.4-FOLD.tsv) | Raw components, integer updates and exterior minima for 164 indexed points. |
| [Final cover](C9.4-ARCS.tsv) | 46 intervals with two directions each. |

## First replay

Extract the complete supplement into a **separate, short directory**. Work in its `C9.4` subdirectory. The reference environment uses Windows x64, CPython 3.12.14 and NumPy 2.3.5. Use one job at a time, assertions enabled and UTF-8 mode. Write logs outside the extraction. The first checks use the standard library.

~~~powershell
$env:PYTHONUTF8 = "1"
Remove-Item Env:PYTHONOPTIMIZE -ErrorAction SilentlyContinue
python -B verify.py index
python -B checks/coverage.py
python -B checks/spectra.py
python -B checks/minors.py
python -B checks/transfer.py
~~~

The internal README gives full numerical replay instructions, including `python -B checks/selected.py ../compact --all` for a resumable traversal of all selected trees. The coverage check reads the traversal records. The [clean-extraction test](C9.4-clean-replay.txt) includes two new full compact traversals as a packaging check. The [results](RESULTS.md) give the provenance of the other runs.

The outer PDF, TeX, patch and six TSV files match the corresponding files inside the supplement. The outer guides use links suitable for this directory. [SHA-256 checksums](C9.4-SHA256SUMS.txt) cover the other files here. The extracted supplement has its own SHA256SUMS. These are integrity checks. The candidate is unsigned.
