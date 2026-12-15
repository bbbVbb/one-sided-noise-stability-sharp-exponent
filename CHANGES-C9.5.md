# Changes from C9.4

This version gives the matching comparison and the complete list of equality cases as a computer-assisted theorem. The paper specifies the reductions, the finite inequalities and how the calculations establish them. The supplement is part of the proof.

## Mathematical additions

* Section 8 connects each comparison to its inputs in order of use, including the separation between pointwise comparisons and exclusion at a minimum. It explains the historical strip labels and the two stages of propagation.
* Appendix A supplies the directed bounds for the two outer majority shells and the truncation, rounding and matrix test for adjacent levels. These derivations replace the need for old audit notes mentioned in archived files. It also gives the upper cost for the two anchors on opposite sides of the proposed minimum.
* Appendices C and D explain the change of upper label in row 82, the treatment of row 32, the earlier spectral prices (including weights below one half) and the signed integer ranges for the Max controls.
* Appendix F distinguishes the spectral bound M₀ from the phase parameter M, with an explicit example in Blade. It also specifies the earlier commutator variants and the intermediate cosine estimate. The power and transfer sections spell out the roles of the 12th, 14th and 20th orders.

## Computations and provenance

The starting point is C9.4, commit `f500a4b50c46d6542a01394e9ea15315d98939ce`. Its supplement SHA-256 is `68bf5f0900f23be13d94f7e9ece32cb11eb0e67de5d6e2d71532b077c724ac7f`. Every file under `Critical9/`, `indices/` and `evidence/` is preserved byte for byte. The command list is unchanged. The serial runner and the TeX reader use the current version name. Historical ledgers and the revision scripts to which their hashes refer retain their original version labels.

The new `review/` directory contains the extra verification scripts, their instructions and the reduced inputs for the price checks. These scripts are separate from the original search and replay programs. The histories of the spatial traversals, the C9.3 spectral diagnostic and the C9.4 rational correction are distinguished in [the verification record](RESULTS.md). The package does not claim a fresh run of all alternative commands, a second implementation of every tree, or formal proof-assistant verification.
