# The upper spectrum of primitive sets with additive relations and no doublings

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · UNIT P4 · Verification package v2.0.0 · 27 December 2026

[Hexagon 2612.07059v2](https://hexagonmath.org/2612.07059v2) · [Previous release](https://github.com/atsuosadahiro-gif/upper-spectrum-primitive-sets-companion/releases/tag/v1.0.0)

Replaced the connectivity estimate with a deletion preserving both largest labels. Clarified the corrected dependencies and the threshold in Lemma 2 of the companion paper. Added an exact Hausdorff distance formula for the normalized upper spectrum. The classification is unchanged.

The three revised papers are available at [P2 v2](https://hexagonmath.org/2612.06973v2) · [P3 v2](https://hexagonmath.org/2612.07011v2) · [P4 v2](https://hexagonmath.org/2612.07059v2). The submitted main.tex and ancillary script are unchanged, including references to earlier editions. The replay uses an identical copy of the ancillary script at `revision.py`.

## Reproduction

Run from the unpacked directory on Linux with Bash, Python 3.10+ (standard library, assertions enabled), coreutils and diffutils.

    sha256sum -c SHA256SUMS
    bash replay.sh

The first command verifies the distributed files before rebuilding. To typeset main.tex separately, run pdflatex -halt-on-error main.tex twice with TeX Live. PDF metadata and fonts can vary.

The checks/ tree reruns the finite certificates at the two thresholds. The original and lower directory names refer to threshold choices. Both use the revised deletion estimate. The replay compares output to results.log and border.log, then regenerates revision/ in a temporary directory. Bounds.csv records strict inequalities. Distance.csv uses exact arithmetic in Q(sqrt(5)) for orders 6 through 150. Read each pair a,b as (a+b phi)/scale, where phi is the golden ratio and scale is F_(t+1). Forward is finite to limiting, reverse is limiting to finite, and distance takes the larger value. The finite computation includes one extra period and the limit point. The tail bound is in Appendix B.

These computations test finite cases and do not certify the general proof.

ChatGPT assisted substantially with the manuscript and verification code. © 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
