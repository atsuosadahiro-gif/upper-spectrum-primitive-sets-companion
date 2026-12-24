# The upper spectrum of primitive sets with additive relations and no doublings

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Verification package v1.0.0 · 24 December 2026

[Hexagon preprint 2612.07059v1](https://hexagonmath.org/2612.07059v1). The source matches the submitted main.tex. The PDF is the local build. The verification files are distributed separately from the preprint.

## Reproduce the checks

Run `sha256sum -c SHA256SUMS` in the extracted ZIP directory before starting.

Compile main.tex twice with pdfLaTeX. The document uses Latin Modern, microtype, amsmath, amsthm, geometry, booktabs, fancyhdr, xcolor and hyperref.

Run bash replay.sh with Python 3.10 or later, diff and standard shell utilities. Keep assertions enabled. The script compares the main checks and the appendix calculation with results.log and border.log. No network access or external packages are needed for these checks.


The original and lower threshold runs must reproduce the same reference output. The audit includes 198 signed matrices and 3,553 induction boundary cases. The appendix script checks four matrices in six arrangements each. The optional exploratory C++ search and historical working notes are excluded. See the [first maximum](https://hexagonmath.org/2612.06973v1) and [second maximum](https://hexagonmath.org/2612.07011v1) papers for prior results.

## Attribution

ChatGPT generated the arguments, text and verification programs under the author’s direction. These finite checks do not establish the general proof independently. See the disclosure in the manuscript.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
