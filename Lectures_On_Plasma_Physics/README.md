# Lectures on Plasma Physics

Notes on plasma physics: ionisation and the Saha equation, plasma frequency and Debye shielding, collisions, particle motion and drifts in magnetic fields, adiabatic invariants and kinetic theory.

| | |
|---|---|
| **Language** | English (the LaTeX setup uses `babel` in Spanish) |
| **Progress** | 80 % |
| **Length** | 38 pages |
| **Compiled PDF** | [`Lectures_On_Plasma_Physics.pdf`](Lectures_On_Plasma_Physics.pdf) |

## Progress

| Section | Status | Progress |
|---|:---:|---:|
| 1. INTRODUCTION | 🟡 | 75 % |
| 2. PLASMA FREQUENCY | 🟡 | 83 % |
| 3. Collisions a macroscopic vision | ✅ | 100 % |
| 4. Particles movement in magnetic fields | 🟡 | 75 % |
| 5. Drift movements in non uniform stationary magnetic fields | 🟡 | 50 % |
| 6. Adiabatic invariants | ✅ | 100 % |
| 7. Boltzmann-Maxwell theory | 🟡 | 75 % |
| 8. Sommerfeld quantization | ✅ | 100 % |
| 9. Laplacian in spherical coordinates | ✅ | 100 % |

✅ written · 🟡 partial · ⬜ pending

The percentage counts the final headings (those with no sub-headings) present in the source: written counts 1, partial 0.5 and empty 0. It measures how much of the planned structure has text, not its quality or how well it has been proofread. Figures computed on 12 December 2026.

## Table of contents

<details>
<summary><b>1. INTRODUCTION</b></summary>

- Definitions and general properties *(partial)*
- Saha's formula and the ionization grade
  - Hydrogen atom energy levels

</details>

<details>
<summary><b>2. PLASMA FREQUENCY</b></summary>

- Quasi-neutrality
- Debye's shielding
- Plasma parameters *(partial)*

</details>

<details>
<summary><b>3. Collisions a macroscopic vision</b></summary>

- Collisions frequency

</details>

<details>
<summary><b>4. Particles movement in magnetic fields</b></summary>

- Drift of particles in electromagnetic fields
- Example and relation between $E$ and $B$ *(partial)*

</details>

<details>
<summary><b>5. Drift movements in non uniform stationary magnetic fields</b></summary>

- Magnetic field $\vec{B}$ with constant magnitude but with a light curve *(partial)*
- $\vec{B}$ parallel to the x-axis with a variation along the z-axis *(partial)*

</details>

<details>
<summary><b>6. Adiabatic invariants</b></summary>

- Slow temporal variations of the electric and magnetic field

</details>

<details>
<summary><b>7. Boltzmann-Maxwell theory</b></summary>

- Kinetic theory: From Liouville to BBGKY
- Boltzmann equation: The theory of one particle *(partial)*

</details>

<details>
<summary><b>8. Sommerfeld quantization</b></summary>

- *(no sections)*

</details>

<details>
<summary><b>9. Laplacian in spherical coordinates</b></summary>

- *(no sections)*

</details>

## Pending work and known issues

- The partial sections have unfinished derivations or very little text, including one demonstration still to be typed.
- The abstract is empty and `bibliografia.bib` has no entries.
- `main.tex` currently compiles with errors (the first one is on the title page, line 76).
- The logo is referenced as `LoGOTS.png` but the file is `loGOTS.png`, which fails on case-sensitive systems.

## Building

You need a LaTeX distribution (TeX Live or MacTeX). From the repository root:

```bash
cd Lectures_On_Plasma_Physics
pdflatex main.tex
pdflatex main.tex
```

## Technical information

- **Class:** `article`, 11 pt, letter
- **Main packages:** `amsmath`, `amssymb`, `graphicx`, `subcaption`, `hyperref`, `geometry`, `fancyhdr`, `babel`
- **Bibliography:** `bibliografia.bib`, 0 entries, `apalike` style
- **Included figures:** 13
- **Custom environments:** `myteo`, `myDef`, `myAxiom`

## Folder layout

```
main.tex           the whole text
Figures/           figures
bibliografia.bib   bibliography (empty)
```

[Back to the repository](../README.md)
