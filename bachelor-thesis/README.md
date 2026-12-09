# Bachelor's Thesis — Bullseye resonators and DBRs for single-photon extraction

LaTeX source of my Bachelor's Thesis (Grado en Ingeniería Física, Universitat
Politècnica de València), carried out at the Nanophotonics Technology Center
(NTC-UPV): design and optimisation of circular Bragg gratings (bullseye) and
distributed Bragg reflectors (DBR) to improve single-photon extraction from
GaSb/AlGaSb quantum dots emitting in the telecom C-band (1550 nm), simulated
with FDTD.

The compiled PDF is available in the repository's *Releases*. It is laid out for
double-sided printing (A4, asymmetric margins: 3 cm inner, 2 cm outer).

## Author and supervision

- **Author:** Mateo Gajic Sales.
- **Supervisors (tutores) of this Bachelor's Thesis:** Víctor Jesús Gómez
  Hernández, Fernando Martín Romero and Laura Monge Bartolomé.

## Funding and acknowledgements

This work was carried out at the Nanophotonics Technology Center (NTC) of the
Universitat Politècnica de València within the framework of the ZEUS project,
funded by the European Union under grant agreement No. 101161465, and the
MERLIN project (PID2024-162261NB-I00), funded by
MICIU/AEI/10.13039/501100011033 and by the European Regional Development Fund,
European Union. The work was conducted under the supervision of Víctor J. Gómez,
Fernando Martín Romero and Laura Monge Bartolomé; Prof. Gómez leads the
associated activities at the NTC.

The work was also supported by the GABRIEL project (CNS2023-145093), funded by
the Agencia Estatal de Investigación of the Ministerio de Ciencia, Innovación y
Universidades through MICIU/AEI/10.13039/501100011033 and by the European Union
NextGenerationEU/PRTR. Laura Monge Bartolomé acknowledges financial support from
the Generalitat Valenciana under grant CIAPOS/2024/307, and Fernando
Martín-Romero acknowledges financial support from the Generalitat Valenciana
under grant CIACIF/2022/188.

## License and ownership

Original content is licensed under **CC BY-NC-ND 4.0** (see
[`../LICENSE`](../LICENSE)). Logos, the UN SDG image, the ETSIT-UPV template
elements and one adapted third-party figure are **not** covered — see
[`../NOTICE.md`](../NOTICE.md).

## Folder layout

```
main.tex            entry point (XeLaTeX)
preamble.tex        packages, styles, glossary and bibliography setup
Contents/           chapters, front matter (00-procedures/) and bibliography
Appendix/           appendices
Figures/            figures (PDF/PNG) and TikZ sources
Logos/              institutional logos (not covered by the license)
.latexmkrc          build configuration (XeLaTeX with -shell-escape)
```

## Build

You need a TeX distribution with XeLaTeX and `biber`, `latexmk`, Python
`Pygments` (the preamble uses `minted`) and the *Times New Roman* font.
From the repository root:

```bash
cd bachelor-thesis
latexmk
```

The included `.latexmkrc` already selects XeLaTeX with `-shell-escape`.

The path to the project must not contain spaces or `~`.
If Times New Roman is not available (e.g. on Linux), change `\setmainfont` in
`preamble.tex` to *TeX Gyre Termes*. On Overleaf, select XeLaTeX as the compiler.
