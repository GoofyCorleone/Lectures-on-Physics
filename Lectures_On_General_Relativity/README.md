# Lectures on General Relativity

Lecture notes on general relativity: history, differential geometry, the field equations, black-hole solutions and gravitational waves.

| | |
|---|---|
| **Language** | English |
| **Progress** | 97 % |
| **Length** | 194 pages |
| **Compiled PDF** | [`out/main.pdf`](out/main.pdf) |

## Progress

| Chapter | Status | Progress |
|---|:---:|---:|
| 1. The History of General Relativity | ✅ | 100 % |
| 2. Differential Geometry | ✅ | 100 % |
| 3. The Theory of General Relativity | ✅ | 100 % |
| 4. Exact Solutions to Einstein's Equations: Black Holes | 🟡 | 86 % |
| 5. Gravitational Waves | ✅ | 100 % |

✅ written · 🟡 partial · ⬜ pending

The percentage counts the final headings (those with no sub-headings) present in the source: written counts 1, partial 0.5 and empty 0. It measures how much of the planned structure has text, not its quality or how well it has been proofread. Figures computed on 12 December 2026.

## Table of contents

<details>
<summary><b>1. The History of General Relativity</b></summary>

- Motion in the Ancient World
  - The Aristotelian Cosmos
  - Ptolemy and the Mathematics of the Heavens
- The Arabic Custodians of Motion
- The Latin West Breaks with Aristotle
  - Buridan's Impetus
  - Copernicus and Kepler
  - Galileo and the First Principle of Relativity
- Newton and the Absolute Stage
- The Geometers Who Prepared the Ground
  - Gauss and the Curvature Hidden Inside a Surface
  - Riemann's Prophecy
- Einstein's Long Road to General Relativity
- Riemann, Hilbert and the Question of Theft
- Confirmation: From the Trenches to the Eclipse
- Beyond General Relativity

</details>

<details>
<summary><b>2. Differential Geometry</b></summary>

- A brief history of geometry
  - Geometry as the measurement of the earth
  - Euclid and the tyranny of the fifth postulate
  - The long assault on the parallel postulate
  - The birth of non-Euclidean geometry
  - Gauss, Riemann and the turn inwards
  - From absolute differential calculus to the modern theory
  - Why differential geometry is the language of relativity
- Differentiable manifolds
  - A dictionary
  - Manifolds, charts and atlases
  - Smooth functions
  - Curves and vectors
  - Covectors and one-forms
  - Tensors
  - Tensor fields
  - Commutator
  - Non-coordinate bases
  - Integral curves
  - A worked example: the two sphere
  - Why the partial derivative is not enough
- The Lie derivative
  - Pull back and push forward
  - The flow of a vector field
  - The Lie derivative

</details>

<details>
<summary><b>3. The Theory of General Relativity</b></summary>

- Conventions and notation
- Introduction to general relativity
  - The incompatibility between the Newtonian gravity with the special relativity
  - Weak equivalence principle
  - Experimental evidence for a general relativity theory
  - Einstein's equivalence principle and the space-time
- First steps on general relativity
  - Metric tensor
  - Proper time and an introduction to paths
  - Covariant derivative
  - The Lie derivative and the covariant derivative
  - Levi-Civita connection
  - Geodesics
- Riemann's tensor
  - Curvature of the Levi-Civita connection
  - Properties related to the Riemann's tensor
  - Geodesic deviation
- Gravitation and the Einstein's field equation
  - Newtonian limit
  - Einstein's field equations

</details>

<details>
<summary><b>4. Exact Solutions to Einstein's Equations: Black Holes</b></summary>

- The Schwarzschild solution
  - The ansatz
  - The Christoffel symbols
  - The Ricci tensor
  - Solving the vacuum equations
  - Identifying the constant and reading the solution
- Observers and symmetries
  - Tetrads and what an observer measures
  - Killing vectors and conserved quantities
- The Einstein-Maxwell equations
  - Maxwell's theory on a curved background
  - The coupled system from a single action
  - Why the system is consistent, and where the Lorentz force comes from
  - The Reissner-Nordström solution
  - The importance and reach of the Einstein-Maxwell equations
- The Kerr solution *(pending)*
- The Kerr-Newman solution *(pending)*

</details>

<details>
<summary><b>5. Gravitational Waves</b></summary>

- Lorenz Gauge and gravitational waves
- Gravitational waves
  - Traceless transverse gauge
  - Effects of the gravitational radiation on the matter
- The generation of gravitational waves
  - The retarded solution of the wave equation
  - Why there is no monopole and no dipole radiation
  - The quadrupole formula
  - The energy carried away by the waves

</details>

## Pending work and known issues

- Chapter 4: the Kerr and Kerr-Newman solutions are still to be written.
- There are no proposed exercises yet.

## Building

You need a LaTeX distribution (TeX Live or MacTeX) with `latexmk`. From the repository root:

```bash
cd Lectures_On_General_Relativity
latexmk -pdf -outdir=out main.tex
```

## Technical information

- **Class:** `book`, 11 pt, letter, two-sided
- **Main packages:** `amsmath`, `amssymb`, `mathrsfs`, `graphicx`, `hyperref`, `natbib`, `braket`, `titlesec`, `epigraph`, `chapterbib`, `babel` (English)
- **Bibliography:** `bibliografia.bib`, 61 entries, `apalike` style
- **Included figures:** 27
- **Custom environments:** `myteo`, `myDef`, `myPrinciple`, `myAxiom`

## Folder layout

```
main.tex           root document
Abstract/          abstract and acknowledgements
Chapter N/         chapN.tex and its figures
Figures/           cover logos
Figures SVG/       editable Inkscape sources
bibliografia.bib   bibliography
out/               build files
```

[Back to the repository](../README.md)
