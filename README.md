# Lectures on Physics

This repository contains a collection of physics lecture notes that I have written in **LaTeX** over the years. Each set of notes is accompanied by original figures created with **Inkscape**, available in both PDF (for direct inclusion in the documents) and SVG (editable) formats.

## Included courses

| Course | Language of the text | Progress | Pages |
|---|---|---:|---:|
| [Lectures on Optics](Lectures_On_Optics/README.md) | English | 100 % | 346 |
| [Lectures on General Relativity](Lectures_On_General_Relativity/README.md) | English | 97 % | 194 |
| [Óptica Cuántica (Quantum Optics)](Lectures_On_Quantum_Optics/README.md) | Spanish | 96 % | 295 |
| [Lectures on Plasma Physics](Lectures_On_Plasma_Physics/README.md) | English | 80 % | 38 |
| [Lectures on Special Relativity](Lectures_On_Special_Relativity/README.md) | English | 38 % | 12 |
| [Física 1: Mecánica (Physics 1: Mechanics)](Lectures_On_Physics_1_Mechanics/README.md) | Spanish | ≈ 35 % of the course | 181 |

Progress is the share of the planned sections that already have text. It does not measure quality or proofreading. For Mechanics, whose later chapters are not yet laid out, it is an estimate of the whole course. Each folder has its own README with the table of contents, pending work and technical details. Figures as of 12 December 2026.

Courses on Statistical Physics, Electrodynamics and Quantum Mechanics are planned and do not have a folder yet.

## Repository structure

Each course lives in its own folder, which contains:

- A main LaTeX file, `main.tex`.
- One `.tex` file per chapter in the book-length courses (`Chapter N/` or `Capitulo N/`). The two short courses keep all their text in `main.tex`.
- Figures in **PDF**, which the documents include, and the editable **SVG** sources made with Inkscape where available.
- A `.bib` bibliography file.
- In the book-length courses, an `out/` folder with the build files and the latest PDF.

## Compiling the notes

You need a LaTeX distribution such as [TeX Live](https://tug.org/texlive/) or [MiKTeX](https://miktex.org/).

For Optics, General Relativity, Quantum Optics and Mechanics:

```bash
cd Lectures_On_Optics
latexmk -pdf -outdir=out main.tex
```

For Special Relativity and Plasma Physics:

```bash
cd Lectures_On_Plasma_Physics
pdflatex main.tex
bibtex main      # only if the document has citations
pdflatex main.tex
pdflatex main.tex
```

Folder names are case-sensitive in git, so type them exactly as shown.

## Additional dependencies

- **Inkscape**, to view or edit the SVG figures.
- Common LaTeX packages (`amsmath`, `amssymb`, `graphicx`, `hyperref`, `natbib`, etc.), included in full LaTeX distributions.

## Contributions

If you find errors, have suggestions, or wish to contribute additional material, you are welcome to do so! Feel free to open an issue or submit a pull request. Any help in improving these notes is appreciated.

## License

No license has been defined yet.

## Contact

If you have questions or comments, you can reach me at [miguel2258037@correo.uis.edu.co] or visit my GitHub profile: [@GoofyCorleone](https://github.com/GoofyCorleone).

---

I hope you find these notes useful and enjoy exploring them as much as I enjoyed writing them!
