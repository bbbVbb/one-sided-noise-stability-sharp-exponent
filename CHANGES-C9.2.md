# Changes from C9.1 to C9.2

**The sharp upper exponent for one-sided noise stability on the Boolean cube**  
Fangge Cui · 15 December 2026

The theorem, its isolating box, the exceptional equality, the higher-order obstruction and the conditional nature of the computer-assisted proof are unchanged. The source is a single TeX file. The supplement has its own manifest and includes the identical paper and source.

## Proof

| Place | Change |
|---|---|
| Sections 1–4 | Distinguish the complementary sum and the half-order problem. Relate the fixed-correlation crossing in Vu Khac Ky's manuscript, the strict numerical upper bound in the order-nine notes and the 49/5 manuscript to the optimized contact. Use the computed curvature bound in the contact test. Track a strict increase under sorting and the two head caps at the join. |
| Section 6 | Specify the discrete value-error grid and retain the derivative bounds up to the far point. |
| Section 8 | Report the scope of the 164 point runs, the separate rational checks and the different types of evidence for the 285 commands. Identify the primary row-50 calculation. |
| Appendix A | Prove the sign at .75 from positive linear barriers on the forty boxes. Give a second proof by taking the minimum on a closed interval with the original 57 rows. Keep the actual endpoint data for the other joins. |
| Appendix B | Show the oriented expectation, the edge normalization, the fourth-power estimate, the gradient pairing and the two admissible complete tests at .365. |
| Appendix C.4 | Identify the same fixed minimum for all 25 anchors, give the radii, justify the sign before extending the integral and prove the paired bound 10760. Work through two anchors. |
| Appendix F | Expand the first-edge cancellation and the Cauchy bound for the raising operator. |

## Files and evidence

All Python programs, including the runner, and every pre-existing numerical input, log and index agree byte for byte with C9.1. The original command list is retained. Prose and links in selected background notes were edited. The local Max and Caps inventories remain intact. The R5 and R9 subset inventories and the package inventory were regenerated.

See `PATHS.md` inside the supplement for replacements of historical references. The files in `evidence/` give the two generations of point results, the directional calculations and the command-by-command record. The latter is a snapshot. Read the definitions and cutoff in `RECORD.md` before interpreting the results. These counts do not imply completion of a new full replay.

## Checking the distribution

The detached Ed25519 signature is for the exact bytes of `C9.2-SHA256SUMS.txt`. In a directory containing the distributed files, a verifier with OpenSSL 3 can use

~~~text
openssl pkeyutl -verify -pubin -inkey C9.2-public.pem -rawin -in C9.2-SHA256SUMS.txt -sigfile C9.2-SHA256SUMS.sig
~~~

Then verify the listed SHA-256 digests. The public key belongs only to this file set. Its fingerprint must be compared through a trusted channel for an authenticated comparison. The signature conveys no personal identity, independent timestamp or assessment of the mathematics.


