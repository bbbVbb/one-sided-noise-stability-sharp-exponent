# The sharp upper exponent for one-sided noise stability on the Boolean cube

**Fangge Cui** · Preprint C9.2 · 15 December 2026

[Read the paper](Cui-Upper-C9.2.pdf) · [LaTeX source](Cui-Upper-C9.2.tex) · [Computational supplement](Cui-C9.2-supplement.zip) · [Replay ledger](C9.2-replay.tsv) · [Revision notes](CHANGES-C9.2.md)

## Main result

For a balanced Boolean indicator on a finite uniform cube, when does a single coordinate maximize the one-sided moment of its noise average?

Theorem 1.1 gives a computer-assisted argument, subject to the certificate checks in Section 8, for every dimension and every correlation $-1 \leq \rho \leq 1$ throughout the interval

$$
2 \leq b \leq b_A, \qquad b_A = 9.861349946653404739\ldots
$$

Sections 1 and 2 define the endpoint by a tangency and an isolating box. At the endpoint, three-bit majority ties a coordinate at one interior absolute correlation. At that same correlation, it beats the coordinate for every larger exponent.

## Checking the argument

The [ledger](C9.2-replay.tsv) records the evidence available on 15 December 2026 at 20:37:10 UTC+11. It separates 43 runs through the reduced package, 21 runs of the same commands in the full archive, 164 point calculations using the original implementation, and 57 entries pending at the cutoff. A fresh end-to-end replay of all 285 entries and a full formal verification remain open at this cutoff.

Extract the [supplement](Cui-C9.2-supplement.zip) to a short path. From its `C9.2` directory, with Python assertions enabled, run

```text
python -B -X utf8 verify.py index
python -B -X utf8 verify.py quick
```

These commands check the inventories, recorded geometry and four short calculations. For the full replay instructions and dependencies, read `README.md` and `RECORD.md` inside the archive.

## File integrity

The [SHA-256 manifest](C9.2-SHA256SUMS.txt) covers the paper, source, supplement, ledger, revision notes and public key. The [revision notes](CHANGES-C9.2.md) explain how to verify the [detached signature](C9.2-SHA256SUMS.sig) with the [Ed25519 public key](C9.2-public.pem).
