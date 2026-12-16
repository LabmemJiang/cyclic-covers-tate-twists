# Geometric Support for Cyclic Covers and Effective Tate Twists

**Kenan Jiang** · Preprint

[Read the paper · 9 pages](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/cyclic-covers-tate-twists)

The paper constructs divisor supports for exterior powers associated with ramified cyclic covers of degrees three, four and six. Under a full special linear group hypothesis it identifies the first step of geometric coniveau on all powers of the associated product with a CM elliptic curve.

The curve $y^3=x^8-x-1$ gives a simple summand with Hodge numbers $(15,40,15)$ on a fixed smooth projective surface. For specified constituents of its tensor powers, the least degree of realization on an abelian variety is $4h-2\lfloor h/3\rfloor$.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
