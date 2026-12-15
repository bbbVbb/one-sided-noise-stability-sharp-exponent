# The sharp upper exponent for one-sided noise stability on the Boolean cube

**Fangge Cui · C9.3 · 16 December 2026 · Revised preprint**

[Paper](Cui-Upper-C9.3.pdf) · [TeX](Cui-Upper-C9.3.tex) · [Supplement](Cui-C9.3-supplement.zip) · [Changes](CHANGES-C9.3.md) · [Proof route](DEPENDENCIES.md) · [Recomputation](RESULTS.md)

Section 2 gives the strict majority obstruction for every larger real order. The reverse inequality and the exclusion of additional equalities remain conditional on the specified certificate obligations. No previous signature applies to these files.

Extract the complete supplement to a short local path. Run the following inside its C9.3 directory with 64-bit CPython 3.12, NumPy 2.3.5 on Windows, UTF-8 enabled and assertions on. Use one numerical worker. Read its README before any large replay.

~~~powershell
python -B -X utf8 verify.py index
python -B -X utf8 verify.py quick
python -B -X utf8 checks/route.py
python -B -X utf8 checks/parents.py
python -B -X utf8 checks/spectra.py
python -B -X utf8 checks/transfer.py
~~~

The stage ledger is [C9.3-ROUTE.tsv](C9.3-ROUTE.tsv). [C9.3-USE.tsv](C9.3-USE.tsv) distinguishes selected anchors. [C9.3-FOLD.tsv](C9.3-FOLD.tsv) gives the raw price reconstruction. The supplement includes all three tables under indices, the old records and the new logs. Additional evidence links in the documentation refer to that extracted package.

Compile a copy of the TeX source in an empty directory with `tectonic --only-cached --keep-logs Cui-Upper-C9.3.tex` and a provisioned TeX bundle. The outer file hashes are in [C9.3-SHA256SUMS.txt](C9.3-SHA256SUMS.txt).

The [C9.2 tag](https://github.com/bbbVbb/one-sided-noise-stability-sharp-exponent/tree/C9.2) preserves the earlier paper, supplement and signature. Use the C9.2 manifest only for that version.
