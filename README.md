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
| `chapter8.tex` | Chapter 8: Waveguides, Resonant Cavities, and Optical Fibers (book pp. 352–406, scan pp. 377–431) |
| `chapter9.tex` | Chapter 9: Radiating Systems, Multipole Fields and Radiation (book pp. 407–455, scan pp. 432–480) |
| `chapter10.tex` | Chapter 10: Scattering and Diffraction (book pp. 456–513, scan pp. 481–538) |
| `chapter11.tex` | Chapter 11: Special Theory of Relativity (book pp. 514–578, scan pp. 539–603) |
| `chapter12.tex` | Chapter 12: Dynamics of Relativistic Particles and Electromagnetic Fields (book pp. 579–623, scan pp. 604–648) |
| `chapter13.tex` | Chapter 13: Collisions, Energy Loss, and Scattering of Charged Particles; Cherenkov and Transition Radiation (book pp. 624–660, scan pp. 649–685) |
| `chapter14.tex` | Chapter 14: Radiation by Moving Charges (book pp. 661–707, scan pp. 686–732) |
| `chapter15.tex` | Chapter 15: Bremsstrahlung, Method of Virtual Quanta, Radiative Beta Processes (book pp. 708–744, scan pp. 733–769) |
| `chapter16.tex` | Chapter 16: Radiation Damping, Classical Models of Charged Particles (book pp. 745–773, scan pp. 770–798) |
| `figures/figC-NN.tex` | Figure C.NN (`figI-NN` in the Introduction) redrawn in TikZ, one `tikzpicture` per file |
| `figures/figpC-NN.tex` | Unnumbered sketch printed with Problem C.NN |
| `cover/` | Front cover in TikZ (`cover.pdf` is included as a full page) |
| `appendix.tex` | Appendix on Units and Dimensions (book pp. 775–784, scan pp. 800–809) |
| `bibliography.tex` | Bibliography (book pp. 785–790, scan pp. 810–815) |
| `index.tex` | Index (book pp. 791–808, scan pp. 816–831). **Book pages 794 and 795 are missing from the scan** |
| `endpapers.tex` | Inside back cover: Where to Find Key Material on Special Functions, Explicit Forms of Vector Operations (scan pp. 833–834) |

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; `% Source PDF NNN` gives the page of the scan.
- **Index:** `\entry{level}{text}`; `\iref{30}{30f}` links a page number of the printed book to its `\origpage` anchor.
- **Equation numbers:** always explicit, `\tag{1.17}`, so they match the book.
- **Notation:** `\vect{E}` bold vectors, `\bvec{\epsilon}` bold Greek, `\del` the bold ∇ of grad, div and curl, `\nabla^2` the light Laplacian, `\avg{}` and `\aavg{}` for ⟨ ⟩ and ⟨⟨ ⟩⟩.
- **Running heads:** "—SI" after the chapter title names the units, as in the book. `main.tex` changes it to "—G" (Gaussian) before Chapter 11.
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
- Chapter 8: equations 8.1–8.147, Figures 8.1–8.15, Problems 8.1–8.21.
- Chapter 9: equations 9.1–9.188, Figures 9.1–9.8, Tables 9.1 and 9.2, Problems 9.1–9.24.
- Chapter 10: equations 10.1–10.151, Figures 10.1–10.17, Problems 10.1–10.20.
- Chapter 11: equations 11.1–11.171, Figures 11.1–11.9, Problems 11.1–11.31.
- Chapter 12: equations 12.1–12.139, Figures 12.1–12.7, Problems 12.1–12.21.
- Chapter 13: equations 13.1–13.87, Figures 13.1–13.11, Problems 13.1–13.16.
- Chapter 14: equations 14.1–14.128, Figures 14.1–14.18, Problems 14.1–14.27.
- Chapter 15: equations 15.1–15.86, Figures 15.1–15.13, Table 15.1, Problems 15.1–15.16.
- Chapter 16: equations 16.1–16.78, Figures 16.1 and 16.2, Problems 16.1–16.13.
- Appendix: equations A.1–A.13, Tables 1–4. Table 2 is printed sideways, as in the book.
- Bibliography: 154 entries. Index: 1458 entries with 1731 page references, all linked. Both, and the prose of the Appendix, were compared word by word with an OCR of the scan.
- The index has a gap: the scan goes from p. 793 to p. 796, so the entries from the end of "Cross section" through the letter D to the beginning of "Energy" are missing. A boxed note marks the place.
- Index misprints corrected (the printed form is in a comment): "Attentuation", "percursor", "Synchtrotron", and a full stop for a comma after "in undulators". "711" under "Force equation" is kept, with a note that 771 is meant.
- Every figure was compared side by side with the scan. Curves with a formula in the text (for example Figures 1.9, 2.3, 3.14, 5.11, 7.10) are computed, so they can differ slightly from the hand-drawn originals. Halftone shading is replaced by plain grey.
- The left panel of Figure 7.10 follows (7.67) for ω_p/ω_B = 2.0. The printed curves do not: they cross zero near 1.2 and 2.1, where the formula gives 1.56 and 2.56.
- Where a printed curve clearly differs from the formula in the text, it was traced from the scan instead: Figures 8.8, 14.4, 14.5, 14.11(b), 15.5, 16.2 and the dashed electric-charge curve of 15.13. Measured or schematic curves (for example 8.9, 10.4, 10.5, 13.2, 14.16) are traced as well.
- Figure 9.8: the curve "All multipoles" is summed to l = 11, which matches the print; the caption speaks of E9.
- The text was read against the scan, but not proofread a second time line by line.
