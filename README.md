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
| `formulas.tex` | Vector formulas and theorems from the inside front cover (scan pp. 2–3) |
| `preface.tex` | Prefaces to the third, second and first editions (book pp. vii–xiii, scan pp. 10–16) |
| `chapter0.tex` | Introduction and Survey (book pp. 1–23, scan pp. 26–48) |
| `chapter1.tex` | Chapter 1: Introduction to Electrostatics (book pp. 24–56, scan pp. 49–81) |
| `chapter2.tex` | Chapter 2: Boundary-Value Problems in Electrostatics: I (book pp. 57–94, scan pp. 82–119) |
| `chapter3.tex` | Chapter 3: Boundary-Value Problems in Electrostatics: II (book pp. 95–144, scan pp. 120–169) |
| `chapter4.tex` | Chapter 4: Multipoles, Electrostatics of Macroscopic Media, Dielectrics (book pp. 145–173, scan pp. 170–198) |
| `chapter5.tex` | Chapter 5: Magnetostatics, Faraday's Law, Quasi-Static Fields (book pp. 174–236, scan pp. 199–261) |
| `chapter6.tex` | Chapter 6: Maxwell Equations, Macroscopic Electromagnetism, Conservation Laws (book pp. 237–294, scan pp. 262–319) |
| `chapter7.tex` | Chapter 7: Plane Electromagnetic Waves and Wave Propagation (book pp. 295–351, scan pp. 320–376) |
| `figures/figC-NN.tex` | Figure C.NN (`figI-NN` in the Introduction) redrawn in TikZ, one `tikzpicture` per file |
| `figures/figpC-NN.tex` | Unnumbered sketch printed with Problem C.NN |
| `cover/` | Front cover in TikZ (`cover.pdf` is included as a full page) |
| `chapter8.tex` to `chapter16.tex`, `appendix.tex`, `bibliography.tex`, `index.tex` | Empty, not transcribed yet |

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
- Introduction: equations I.1–I.20, Figures I.1–I.5.
- Chapter 4: equations 4.1–4.102, Figures 4.1–4.10, Problems 4.1–4.13.
- Chapter 5: equations 5.1–5.177, Figures 5.1–5.23, Problems 5.1–5.36.
- Chapter 6: equations 6.1–6.169, Figures 6.1–6.9, Table 6.1, Problems 6.1–6.25.
- Chapter 7: equations 7.1–7.128, Figures 7.1–7.16, Problems 7.1–7.30.
- Every figure was compared side by side with the scan. Curves with a formula in the text (for example Figures 1.9, 2.3, 3.14, 5.11, 7.10) are computed, so they can differ slightly from the hand-drawn originals. Halftone shading is replaced by plain grey.
- The left panel of Figure 7.10 follows (7.67) for ω_p/ω_B = 2.0. The printed curves do not: they cross zero near 1.2 and 2.1, where the formula gives 1.56 and 2.56.
- The text was read against the scan, but not proofread a second time line by line.
