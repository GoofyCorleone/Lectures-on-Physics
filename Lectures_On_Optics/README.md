# Lectures on Optics

Lecture notes on optics: a history of the subject, geometrical optics and Descartes ovoids, electromagnetic optics and polarisation, interference, diffraction (including the fractional Fourier transform) and statistical optics.

| | |
|---|---|
| **Language** | English |
| **Progress** | 100 % |
| **Length** | 346 pages |
| **Compiled PDF** | [`out/main.pdf`](out/main.pdf) |

## Progress

| Chapter | Status | Progress |
|---|:---:|---:|
| 1. The loving Story of Optics | ✅ | 100 % |
| 2. Geometrical Optics | ✅ | 100 % |
| 3. Electromagnetic Optics and Polarisation | ✅ | 100 % |
| 4. Interference and Interferometers | ✅ | 100 % |
| 5. Theory of Diffraction | ✅ | 100 % |
| 6. Statistical Optics | ✅ | 100 % |

✅ written · 🟡 partial · ⬜ pending

The percentage counts the final headings (those with no sub-headings) present in the source: written counts 1, partial 0.5 and empty 0. It measures how much of the planned structure has text, not its quality or how well it has been proofread. Figures computed on 12 December 2026.

## Table of contents

<details>
<summary><b>1. The loving Story of Optics</b></summary>

- Optics from Euclid to Huygens
  - Ancient times
  - The arabain period
  - The middle ages
  - The renaissance
  - Newton and Huygens

</details>

<details>
<summary><b>2. Geometrical Optics</b></summary>

- The postulates of geometrical optics and the dark Room
- The Snell-Descartes law and the Fermat's principle
  - The critical angle
  - Refraction by a prism
- The Descartes's ovoid and diopters
- The spherical diopter
  - The Young-Weirstrass points
  - The second spherical diopter
- Objects and images to the infinity
  - Revolution Ellipsoid
  - Revolution Hyperboloid
- Rigurously stigmatic surfaces by reflection
  - The ellipsoidal mirror
  - The hyperboloidal mirror
  - Special cases: the spherical and the plane mirror
  - The parabolic mirror and objects at infinity
- Explicit formulation of the Descartes ovoids
  - The Descartes ovoid as a superconic
  - The explicit formulation
- Special Descartes ovoids
  - Spherovoids, $G=0$
  - Parovoids, $G=-1$
  - Hyperovoids, $G<-1$
  - Prolate and oblate ellipsovoids
- Descartes ovoids and aspheric surfaces
- Approximate stigmatism in the spherical diopter
  - Gauss optics, the paraxial approximation
  - Spherical aberration
  - Focal length for marginal rays
  - The thin lens with aberrations
- Aplanatism
  - The Abbe sine condition

</details>

<details>
<summary><b>3. Electromagnetic Optics and Polarisation</b></summary>

- A historical context of electromagnetic optics and polarisation
- The vector behavior of the electromagnetic radiation
- Maxwell equations are the Schrödinger equation for photons
- Properties of the electromagnetic waves
  - Principal solutions of the electric wave equation
  - Beams with a particular phase and structured light
  - From 3D wavefronts to 2D wavefronts
- Light's polarisation
  - Monochromatic and deterministic formulation: Jones spinors and the polarization ellipse
  - Time evolution of the polarisations: Stokes parameters and the Poincaré sphere
  - The bridge between Jones and Stokes: the stereographic projection
  - Transformations of Polarisation: Jones matrices
  - Transformations of Polarisation: Mueller matrices
  - The Jones theorems
  - Generation of elliptic states: Composition of Waveplates
  - Generation of elliptic states: Polarizers as projection operators

</details>

<details>
<summary><b>4. Interference and Interferometers</b></summary>

- A historical context of interference and interferometers
- How does interference occur?
  - Interference of plane waves
  - Interference of spherical waves
- Interferometers
  - Young interferometer
  - Fresnel biprism
  - Michelson and Morley interferometer

</details>

<details>
<summary><b>5. Theory of Diffraction</b></summary>

- A historical context of diffraction theory: from shadows to the vector world
- Scalar theory of diffraction
- The scalar wave equation (Helmholtz equation)
- The Kirchoff scalar boundary-value problem
  - Green's theorem
  - The Helmholtz-Kirchoff integral theorem
  - The Rayleigh-Sommerfeld formulation
- The Fresnel approximation
  - Example: Fraunhofer diffraction between two confocal spheres
- The Fraunhofer approximation
- The fractional Fourier transformation
  - A historical context of Fourier analysis and of its fractional powers
  - The fractional Fourier transformation as a differential and as an integral operator
  - The role of Fourier analysis in the theory of diffraction

</details>

<details>
<summary><b>6. Statistical Optics</b></summary>

- A historical context of coherence theory
- How is statistical similarity quantified?
- Random variables
  - The sample space and the physical meaning of an event
  - The sigma algebra, or which questions may be asked
  - Measure, the Lebesgue measure and the probability measure
  - Random variables and the meaning of measurability
  - The throw of a die
  - Interference with a beam of random phase
  - Stochastic processes
  - The probability space of the electromagnetic field
  - Stationarity, ergodicity and the right to measure
- The coherence function
  - Manifestations of coherence: the Wiener-Khinchin theorem
  - The wave equation of coherence
  - Propagation of coherence and the direction of time: the van Cittert-Zernike theorem
- From scalar to vector coherence: the depolarisation of light
  - Dynamic states of polarisation and the retarder as a time shift
  - The statistical description: the coherence matrix and the covariance of the Stokes parameters
  - Probability distributions on the Poincaré sphere
  - Depolarisation by a retarder of arbitrary eigenstates
  - The rotating linear retarder
  - Composite waveplates: the biplate and the echoes of the source

</details>

## Pending work and known issues

- The six planned chapters are written.
- The abstract mentions topics that the book does not cover (metamaterials, photonic crystals, quantum technologies, optical fibres, adaptive optics).
- `Lectures_On_Optics.pdf` is an older version. The current one is `out/main.pdf`.
- There are no proposed exercises yet.

## Building

You need a LaTeX distribution (TeX Live or MacTeX) with `latexmk`. From the repository root:

```bash
cd Lectures_On_Optics
latexmk -pdf -outdir=out main.tex
```

## Technical information

- **Class:** `book`, 11 pt, letter, two-sided
- **Main packages:** `amsmath`, `amssymb`, `mathrsfs`, `graphicx`, `hyperref`, `natbib`, `braket`, `titlesec`, `epigraph`, `chapterbib`, `babel` (English)
- **Bibliography:** `references.bib`, 125 entries, `apalike` style
- **Included figures:** 78
- **Custom environments:** `myteo`, `myDef`, `myPrinciple`, `Assumption`

## Folder layout

```
main.tex           root document
Abstract/          abstract
Chapter N/         chapN.tex and its figures
Figures/           cover logos
Figures SVG/       editable Inkscape sources
references.bib     bibliography
out/               build files
```

[Back to the repository](../README.md)
