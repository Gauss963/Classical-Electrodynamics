# Classical-Electrodynamics

A LaTeX transcription of J. D. Jackson, *Classical Electrodynamics*, 3rd edition, reset on A4 (the printed page is about 15 × 23 cm). The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, cover, title page, dedication, table of contents; inputs every part |
| `chapter1.tex` | Chapter 1: Introduction to Electrostatics (book pp. 24–56, scan pp. 49–81) |
| `chapter2.tex` | Chapter 2: Boundary-Value Problems in Electrostatics: I (book pp. 57–94, scan pp. 82–119) |
| `chapter3.tex` | Chapter 3: Boundary-Value Problems in Electrostatics: II (book pp. 95–144, scan pp. 120–169) |
| `figures/figC-NN.tex` | Figure C.NN redrawn in TikZ, one `tikzpicture` per file |
| `figures/figpC-NN.tex` | Unnumbered sketch printed with Problem C.NN |
| `cover/` | Front cover in TikZ (`cover.pdf` is included as a full page) |
| `chapter0.tex`, `chapter4.tex` to `chapter16.tex`, `preface.tex`, `appendix.tex`, `bibliography.tex`, `index.tex` | Empty, not transcribed yet |

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; `% Source PDF NNN` gives the page of the scan.
- **Equation numbers:** always explicit, `\tag{1.17}`, so they match the book.
- **Notation:** `\vect{E}` bold vectors, `\bvec{\epsilon}` bold Greek, `\del` the bold ∇ of grad, div and curl, `\nabla^2` the light Laplacian, `\avg{}` and `\aavg{}` for ⟨ ⟩ and ⟨⟨ ⟩⟩.
- **Running heads:** "—SI" after the chapter title names the units, as in the book. Put `\renewcommand{\bookunits}{---G}` before Chapter 11.
- **Problems:** `\problems`, then `\problem{1.1}` items in a `problemlist`, with parts (a), (b) in `parts`.
- **Transcription notes:** footnotes marked ◇ (`\ednote`). The printed text is kept; the note says what is probably meant.

## Checks

- Chapter 1: equations 1.1–1.82, Figures 1.1–1.10, Problems 1.1–1.24. The book reprints 1.13, 1.14, 1.16, 1.17 in Section 1.7 and uses 1.31 twice.
- Chapter 2: equations 2.1–2.88, Figures 2.1–2.17, Problems 2.1–2.30.
- Chapter 3: equations 3.1–3.187, Figures 3.1–3.14, Problems 3.1–3.27.
- Every figure was compared side by side with the scan. Curves with a formula in the text (Figures 1.9, 2.3, 2.5, 2.11, 2.14, 3.6, 3.14) are computed, so they can differ slightly from the hand-drawn originals. Halftone shading is replaced by plain grey.
- The text was read against the scan, but not proofread a second time line by line.
