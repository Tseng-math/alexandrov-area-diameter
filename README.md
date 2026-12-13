# Area and Intrinsic Diameter of Closed Convex Surfaces

**Tseng** · [Read the paper](area-diameter.pdf) · [LaTeX source](area-diameter.tex)

For every closed convex surface of area $A$ and intrinsic diameter $D$, the paper proves

$$
A \leq \frac{\pi}{2}D^2.
$$

Equality holds precisely for the double of a Euclidean disk of radius $D/2$. The inequality is strict on the boundary of every three-dimensional convex body, and the constant is optimal even for smooth strictly convex surfaces.

## Build the PDF

With a full TeX Live installation, run the following command in this directory.

```sh
latexmk -pdf area-diameter.tex
```

The bibliography is included in the LaTeX file. No separate bibliography processor or auxiliary source files are needed.

**AI Disclosure:** The author selected the problem. AI developed the proof and wrote the manuscript.
