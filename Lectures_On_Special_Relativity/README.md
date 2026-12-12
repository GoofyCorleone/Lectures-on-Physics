# Lectures on Special Relativity

Short notes on special relativity: postulates, light cone, Minkowski space-time, the Lorentz and Poincaré transformations and the composition of velocities.

| | |
|---|---|
| **Language** | English (the LaTeX setup uses `babel` in Spanish) |
| **Progress** | 38 % |
| **Length** | 12 pages |
| **Compiled PDF** | [`Lectures_On_Special_Relativity.pdf`](Lectures_On_Special_Relativity.pdf) |

## Progress

| Section | Status | Progress |
|---|:---:|---:|
| 1. Historical context | ⬜ | 0 % |
| 2. Postulates | 🟡 | 50 % |
| 3. Minkowski's space-time | ✅ | 100 % |
| 4. Lorentz transformations | 🟡 | 67 % |
| 5. Relativistic dynamics | ⬜ | 0 % |
| 6. Differential Geometry | ⬜ | 0 % |
| 7. Relativistic electrodynamics | 🟡 | 50 % |
| 8. Relativistic fluids | ⬜ | 0 % |
| 9. Lorentz's and Poincare's group | ⬜ | 0 % |

✅ written · 🟡 partial · ⬜ pending

The percentage counts the final headings (those with no sub-headings) present in the source: written counts 1, partial 0.5 and empty 0. It measures how much of the planned structure has text, not its quality or how well it has been proofread. Figures computed on 12 December 2026.

## Table of contents

<details>
<summary><b>1. Historical context</b></summary>

- *(pending)*

</details>

<details>
<summary><b>2. Postulates</b></summary>

- Light cone
- Poincaré's transforms *(pending)*
  - Recordatorio *(pending)*

</details>

<details>
<summary><b>3. Minkowski's space-time</b></summary>

- Affine transformation

</details>

<details>
<summary><b>4. Lorentz transformations</b></summary>

- Recordatorio *(pending)*
- Law of composition of speeds
- Proper time and the relativistic effects

</details>

<details>
<summary><b>5. Relativistic dynamics</b></summary>

- Vectorial analysis in the special relativity *(pending)*

</details>

<details>
<summary><b>6. Differential Geometry</b></summary>

- *(pending)*

</details>

<details>
<summary><b>7. Relativistic electrodynamics</b></summary>

- *(no sections)*

</details>

<details>
<summary><b>8. Relativistic fluids</b></summary>

- *(pending)*

</details>

<details>
<summary><b>9. Lorentz's and Poincare's group</b></summary>

- *(pending)*

</details>

## Pending work and known issues

- Still to be written: historical context, relativistic dynamics, differential geometry, relativistic fluids and the Lorentz and Poincaré groups.
- Two demonstrations are marked as pending in the text.
- `main.tex` currently compiles with errors: the preamble is duplicated (two `\documentclass`) and there is a misplaced `&` in one equation.
- `Images/Singular.png` is referenced but the file is `singular.png`, which fails on case-sensitive systems.

## Building

You need a LaTeX distribution (TeX Live or MacTeX). From the repository root:

```bash
cd Lectures_On_Special_Relativity
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Technical information

- **Class:** `article`, 11 pt, letter
- **Main packages:** `amsmath`, `amssymb`, `mathrsfs`, `graphicx`, `hyperref`, `geometry`, `fancyhdr`, `babel`
- **Bibliography:** `Bibliografia.bib`, 1 entries, `apalike` style
- **Included figures:** 5
- **Custom environments:** none

## Folder layout

```
main.tex           the whole text
Images/            figures
Bibliografia.bib   bibliography
```

[Back to the repository](../README.md)
