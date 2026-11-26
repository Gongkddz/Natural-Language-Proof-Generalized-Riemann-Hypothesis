# The Dirichlet generalized Riemann hypothesis

The 322-page manuscript presents a complete, unconditional natural-language
proof of the Dirichlet generalized Riemann hypothesis. It compares two bounds
for the squared covolume of the same family of theta lifts. The prime number
theorem for a fixed modulus converts the resulting prime-power estimate to
the form needed for the zero criterion.

**Authors:** Levent Alpöge and Claude

**Lean-to-natural-language translation:** Kaiwen Jin ([yui.ui.siki@gmail.com](mailto:yui.ui.siki@gmail.com))

## Sources

- [Levent Alpöge's website](https://alpo.ge/) and [original announcement](https://alpo.ge/remark.pdf).
- [Lean formalization (`grh-compact` in `lsernau/grh-lean`)](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/README.md), pinned to commit [`72fead102f663d5c7a407964a13dc0cf9d977207`](https://github.com/lsernau/grh-lean/commit/72fead102f663d5c7a407964a13dc0cf9d977207).
  The fixed-modulus step follows [the prime number theorem argument in the `grh` edition](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeNumberTheorem.lean) at the same commit.
- [Andrew Sutherland's independent verification of this Lean commit](https://math.mit.edu/~drew/shortgrh/).

## Files and build

- [proof-of-GRH.pdf](proof-of-GRH.pdf) is the typeset manuscript.
- `main.tex` is the entry point. The manuscript sections are in `sections/`,
  and `references.bib` is in the repository root.

Build with XeLaTeX and BibTeX from the repository root. The commands use
the timestamp of the checked PDF.

```sh
(
  set -e
  export SOURCE_DATE_EPOCH=1795708800 FORCE_SOURCE_DATE=1 TZ=UTC
  xelatex -interaction=nonstopmode -halt-on-error main.tex
  bibtex main
  xelatex -interaction=nonstopmode -halt-on-error main.tex
  xelatex -interaction=nonstopmode -halt-on-error main.tex
  mv main.pdf proof-of-GRH.pdf
)
```
