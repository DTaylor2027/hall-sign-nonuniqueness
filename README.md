# Identical conductivity laws and opposite Hall signs in isotropic two-phase composites

**Dylan Taylor · Version 1 · 27 December 2026 · Research preprint**

[Read the paper (PDF)](Hall_Sign_V1.pdf) · [Download the source and checks](Hall_Sign_V1_Source.zip) · [View the computed curves](Hall_Sign_Curves.csv)

Can measurements of ordinary conductivity determine the sign of the weak-field Hall effect? Consider two isotropic composites at conductivity contrast 1,379. With the same phase fractions and a constituent Hall ratio of 0.4, both constructions give an effective conductivity of approximately 86.36130 in units of the second phase. Their normalized Hall coefficients are approximately **−0.04760** and **+0.11674**.

## What the paper proves

**Full conductivity curves in the closure.** Two fixed laminate trees at phase-one volume fraction 11/40 have identical scalar conductivities at every positive contrast. At every contrast of at least 1,000 and every constituent Hall ratio from 0 to 1, the effective Hall coefficients divided by the first phase's Hall coefficient lie below −0.004 and above +0.004 respectively. The trees describe limits of successive scale separation.

**Exact finite measurements in connected cells.** For any specified finite list of conductivity values and derivatives, two connected cubic periodic polyhedral cells can match each other exactly on that list. On any prescribed compact interval of contrasts at or above 1,000, their conductivity curves can be arbitrarily close while the Hall coefficients have opposite signs. The cells can depend on the list, interval and tolerance. Equality at every contrast for one fixed pair of finite cells remains open here.

## Relation to the earlier bounds paper

[Bounds on the weak-field Hall effect in isotropic two-phase composites, manuscript Version 3](https://airr.science/papers/ARR-2026-0WDZAS3J038ZSR0Y/versions/v1/) studies bounds at a given contrast. Page 20 of this paper explains what follows from that work at contrast 46. The present paper asks what the entire conductivity curve reveals. It has its own version history. Appendix A proves the interpolation used on pages 17–18.

## Reproduce the calculations

Unzip [the source archive](Hall_Sign_V1_Source.zip) and run the following commands from its parent directory.

```sh
cd Hall_Sign_V1
python3 -I -B verify.py
```

The verifier uses the standard library and was tested on CPython 3.12.16. It checks the file manifest before and after eight transcript comparisons. Keep the directory unchanged for this step. For a separate typesetting build, copy the directory and run `tectonic Hall_Sign_V1.tex` in the copy.

The checks cover rational identities, sign and threshold certificates, and finite examples. The proofs of convergence and existence are analytical. The programs do not construct the matching cells.

## Replication data

- [Data table](Hall_Sign_Curves.csv) contains 201 computed contrasts from 1,000 to 100,000 for constituent Hall ratio **zero**. The example above uses 0.4.
- [Data dictionary](Hall_Sign_Data_README.txt) defines each column and the normalization.
- [Replication archive](Hall_Sign_Data.tar.gz) includes the inputs, Python code, reference transcripts and a standalone verifier.
- [SHA-256 checksums](SHA256SUMS.txt) cover the release files. Use the original downloaded files for byte comparisons.

## Citation and disclosure

Taylor, Dylan (2026). *Identical conductivity laws and opposite Hall signs in isotropic two-phase composites*. Version 1, 27 December 2026. [Research preprint](https://github.com/DTaylor2027/hall-sign-nonuniqueness).

ChatGPT and Codex assisted with derivations, drafting, revisions and verification code. Claude, Gemini and Grok provided automated critiques of earlier drafts. The preprint makes no claim of independent peer review.
