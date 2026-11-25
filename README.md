# The Dirichlet generalized Riemann hypothesis

The 1,048-page manuscript presents a complete, unconditional natural-language
proof of the Dirichlet generalized Riemann hypothesis, based on the argument
and Lean formalization of Levent Alpöge and Claude.

**Authors:** Levent Alpöge and Claude

**Lean-to-natural-language translation:** Kaiwen Jin ([yui.ui.siki@gmail.com](mailto:yui.ui.siki@gmail.com))

## Sources

- [Levent Alpöge's website](https://alpo.ge/) and [original announcement](https://alpo.ge/remark.pdf).
- [Upstream Lean repository](https://github.com/leanprover-community/riemann-hypothesis), pinned to [`40e56bab026552e089d7afcfeff08d2defb9c005`](https://github.com/leanprover-community/riemann-hypothesis/commit/40e56bab026552e089d7afcfeff08d2defb9c005).
- [Andrew Sutherland's independent verification of the Lean submission](https://math.mit.edu/~drew/grh/).

## Files and build

- [main.pdf](main.pdf) is the typeset manuscript.
- `main.tex`, `references.bib`, and `sections/` contain the LaTeX source.

Run these commands in the repository root. Repeat the final command if
LaTeX requests another pass.

```sh
xelatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```
