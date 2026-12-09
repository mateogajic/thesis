# thesis

Source files of my academic theses, one folder per work.

| Work | Folder | Description |
|---|---|---|
| Bachelor's Thesis (Grado en Ingeniería Física, Universitat Politècnica de València) | [`bachelor-thesis/`](bachelor-thesis/) | Design and optimization of Bragg structures (bullseye resonators and DBRs) for single-photon emission in GaSb/AlGaSb quantum dots in the telecom C-band. |

Each folder has its own `README.md` with the author and supervision details,
funding and acknowledgements, and build instructions.

## Author

**Mateo Gajic Sales**

## License and ownership

- Original text, figures and LaTeX sources: **CC BY-NC-ND 4.0** — see
  [`LICENSE`](LICENSE). You may read and share them with credit; no commercial
  use; no modified versions.
- **Not covered by the license:** institutional logos, the UN SDG image, the
  official ETSIT-UPV template elements and one adapted third-party figure — see
  [`NOTICE.md`](NOTICE.md).
- These are not official UPV or NTC publications, and they are provided
  **as is**, without warranty (details in [`NOTICE.md`](NOTICE.md)).

## What is deliberately not in this repository

The [`.gitignore`](.gitignore) keeps out everything that can be regenerated or
is not part of the work:

- LaTeX build files (`.aux`, `.bbl`, `.log`, `.xdv`, `.synctex.gz`, ...), which
  `latexmk` recreates on every build;
- compiled `main.pdf` files — the final PDFs are attached to the GitHub
  *Releases* instead;
- raw simulation output and data (RSoft/MATLAB `.dat`, `.mat`, `.fsp`, ...);
- operating-system and editor files (`.DS_Store`, `.vscode/`).
