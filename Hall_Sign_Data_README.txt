Replication data for "Identical conductivity laws and opposite Hall signs
in isotropic two-phase composites"

Dylan Taylor | Version 1 | 27 December 2026
https://github.com/DTaylor2027/hall-sign-nonuniqueness

WHAT THE DATA SHOW

Two laminate constructions have the same phase-one volume fraction, 11/40,
and the same effective conductivity at every positive contrast. The table
shows their opposite Hall signs at 201 high contrasts when the Hall
coefficient of phase two is zero. The entries are computed from the two
limiting laws. They are dimensionless and contain no experimental data.

The analytical result for connected periodic cells concerns exact matches
at any prescribed finite list of contrasts and derivative orders. Whether
two fixed finite cells can match the entire conductivity law while having
opposite Hall signs remains open in this work.

DATA DICTIONARY

Hall_Sign_Curves.csv is an ASCII, comma-separated table with one header
and 201 data rows. Each value of r occurs once. There are no missing
values. The first column contains integers. The other columns are decimal
representations of binary64 values rounded from exact rational evaluations.

  r                 Conductivity contrast, sigma_1 / sigma_2. The units
                    set sigma_2 = 1. For i from 0 through 200 the grid is
                    round(1000 * 10^(i/100)), from 1000 through 100000.
  s_over_r          Effective conductivity divided by sigma_1. Both trees
                    give this value. Multiply by r to obtain s(r) in units
                    of sigma_2.
  A_minus_over_A1    Effective Hall coefficient of the minus tree divided
                    by A_1, the nonzero Hall coefficient of phase one.
  A_plus_over_A1     Same ratio for the plus tree.

Throughout this table a = A_2 / A_1 = 0. For either branch the tabulated
ratio is h(r) / (s(r)/r)^2, where h is its Hall marker. At r = 1000 the
shared s/r is about 0.06319317 and the two ratios are about -0.00521842
and +0.15602447. Their signs describe reversal or preservation relative
to phase one, regardless of the sign of A_1.

FILES AND REPLAY

Hall_Sign_Data.tar.gz contains the same table and this guide, plus the
calculation inputs and tests. The file curves.csv contains the same rows
without the header for use by the original programs. Retain the original
CSV files for exact comparisons if a spreadsheet or repository changes
the display precision.

From a shell in the download directory, use a fresh extraction.

    tar -xzf Hall_Sign_Data.tar.gz
    cd Hall_Sign_Data
    python3 -I -B verify.py

The checks use the Python standard library with assertions enabled. They
need no downloads, TeX installation or separate copy of the paper. The
verifier checks SHA256SUMS.txt before and after the run. Keep other files
outside the extracted folder. It compares eight programs' output with
expected.txt in a fixed order after normalizing line endings. On success
the last line reads "All eight transcripts matched."

  signs.py        Uses iso_response.py to check the tree formulas, the
                  common law, high-contrast limits and polynomial signs.
  direct.py       Differentiates the full matrix rule at selected contrasts.
  rank.py         Tests finite derivative data and duplicate coordinates.
  series.py       Checks formal identities for Taylor coefficients.
  geometry.py     Tests width and nearest-point inequalities on examples.
  thresholds.py   Isolates sign transitions, checks margins and recomputes
                  all 201 rows of curves.csv from rational functions.
  midpoint.py     Reads the polynomial coefficients directly from the
                  supplied appendix.tex and verifies five identities.
  audit.py        Rechecks bracket endpoints, marker-to-Hall conversions
                  and the comparison at contrast 46.

The programs verify algebra, thresholds and selected examples. The paper
supplies the convergence and existence arguments. The code does not
construct the finite matching cells or solve a field equation.

OPTIONAL REGENERATION

In a separate working copy of the extracted folder, run

    python3 -I -B signs.py --plot

This overwrites curves.csv. Its rows should match Hall_Sign_Curves.csv
after skipping the header. To draw laws.pdf from curves.csv, run
python3 -I -B plot.py in an environment with ReportLab installed.
ReportLab is optional and plays no part in verification.
