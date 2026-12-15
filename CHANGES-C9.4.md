# Changes from C9.3 to C9.4

*Paths to scripts and evidence refer to the extracted [supplement](Cui-C9.4-supplement.zip).*

**Fangge Cui · 16 December 2026 · Revised preprint**

The critical exponent, contact, theorem hypotheses, integer point files, recorded prices, derivative tables and interval endpoints are unchanged. All 1,797 files in `Critical9` have the same SHA-256 hashes as in C9.3.

* **Section 8** now separates complete command runs from batch and component checks. It gives the compact traversal counts for all 116 selected points. The example at Blade/by612 connects an attained spatial threshold to a strict directed estimate.
* **Appendix A** identifies the separate roles of branches 39 and 40 and explains the allowed negative bound at .450. The Max count distinguishes the 20 entries, the eight points used in the smaller-weight comparison and the two starting prices at .750.
* **Appendix E** gives the oriented edge calculation, the zero-gradient case and the three polynomial coefficients for rational certification of an affine support.
* **Appendix F** supplies the sixth- and fourth-moment knot arguments, the phase bound without a fourth-moment gain, the degree-three remainder, the common interpolation at a cap crossing and the two limiting tail layers.
* **Arithmetic correction.** The C9.3 auxiliary matrix checker divided an integer zero by two. The patch (`evidence/spectra.patch`) uses a rational zero and checks the types of the six entries. The integer check (`checks/minors.py`) tests 41,328 principal minors. The historical comparison (`evidence/revision/regression.log`) finds rounding differences in the second layer of every table. No pass decision or price changes. The original point kernels remain intact.
* **Evidence.** [Results](RESULTS.md) describe the three calculation records and the limits of the checks. [Coverage](C9.4-COVERAGE.tsv) gives one status per identifier. [The traversal register](C9.4-COMPACT.tsv) and cut records (`evidence/followup/cuts.tsv`) give the selected compact minima. New review scripts test the additional E and F calculations.

The numerical checks support the stated certificate implications. The all-dimensional converse and the corresponding equality classification retain their certificate hypotheses. No earlier signature applies to this edition.
