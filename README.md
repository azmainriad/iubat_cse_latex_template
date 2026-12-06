# IUBAT BCSE Thesis LaTeX Template (Ready-to-Use)

A clean, ready-to-write LaTeX template for **Bachelor of Computer Science and Engineering (BCSE)** undergraduate theses at the **Department of Computer Science and Engineering, IUBAT—International University of Business Agriculture and Technology**.

Unlike a verbose instructional template, this repository provides a **minimal, start-writing-immediately structure**: short 2–3 line prompts under each heading, one sample figure, three sample equations, two publication-style `booktabs` tables, IEEE referencing, and official IUBAT frontmatter and BAETE appendices.

> **New to LaTeX?** Read **[`Thesis-Writing-Manual.pdf`](Thesis-Writing-Manual.pdf)** first for a complete beginner's walkthrough.
> You can also preview **[`main.pdf`](main.pdf)** to inspect the compiled 26-page sample output.

---

## 1. What This Repository Contains

```text
iubat_cse_latex_template/
├── main.tex                    # Master document (always compile this file)
├── thesis-config.tex           # Central metadata: title, authors, IDs, supervisors, semester
├── references.bib              # IEEE BibTeX bibliography database
├── main.pdf                    # Compiled ready-to-use sample PDF (26 pages)
├── Thesis-Writing-Manual.pdf   # Complete beginner's guide to using this template
├── latexmkrc / .gitignore      # Automated build config & temporary file ignore rules
│
├── frontmatter/                # Official preliminary pages (Roman numerals i, ii, ...)
│   ├── title-page.tex          # Cover page (auto-filled from thesis-config.tex)
│   ├── approval.tex            # Examination & Approval page (auto-filled)
│   ├── transmittal.tex         # Letter of Transmittal
│   ├── declaration.tex         # Student's Declaration
│   ├── certification.tex       # Supervisor's Certification
│   ├── abstract.tex            # Abstract (max 500 words) & Keywords
│   └── acknowledgement.tex     # Personal Acknowledgments
│
├── chapters/                   # Ready-to-write main chapters (Arabic numerals 1, 2, ...)
│   ├── chapter1-intro.tex      # Ch. 1: Introduction (1.1–1.9 + sample objectives list)
│   ├── chapter2-lit-review.tex # Ch. 2: Literature Review (2.1–2.3.1 + IEEE citation examples)
│   ├── chapter3-methodology.tex# Ch. 3: Methodology (sample logo figure + 3 sample equations)
│   ├── chapter4-results.tex    # Ch. 4: Results & Discussion (2 booktabs sample tables)
│   └── chapter5-conclusion.tex # Ch. 5: Conclusion & Future Work (5.1–5.5)
│
├── appendices/                 # Official departmental compliance forms
│   ├── appendix-kpa.tex        # Appendix A: BAETE KPA Justification Form (K, P, A tables)
│   └── appendix-plagiarism.tex # Appendix B: Plagiarism Report attachment (< 25% similarity)
│
└── figures/                    # Store your own diagrams, plots, and plagiarism PDF here
    ├── README.md               # Quick figure & caption guide
    └── essentials/             # DO NOT DELETE OR MOVE
        ├── iubat_cse_logo.jpg  # Combined CSE & IUBAT monogram (Title Page + Ch. 3 sample)
        └── iubat_heading.jpg   # Official IUBAT banner (Appendix A)
```

---

## 2. Quick Start

### Option A: Overleaf (Easiest — No Installation)
1. Click **Code $\rightarrow$ Download ZIP** on this repository.
2. Open [Overleaf](https://www.overleaf.com/) $\rightarrow$ **New Project** $\rightarrow$ **Upload Project** and upload the `.zip`.
3. Under **Menu**, set **Compiler** to **pdfLaTeX** and **Main document** to `main.tex`, then click **Recompile**.

### Option B: Local Compilation with TeXstudio (Recommended)
1. Install a TeX distribution + [TeXstudio](https://www.texstudio.org/):
   - **Windows:** [MiKTeX](https://miktex.org/download) + TeXstudio
   - **macOS:** [MacTeX](https://www.tug.org/mactex/) + TeXstudio
   - **Linux:** `sudo apt install texlive-full texstudio`
2. Open **`main.tex`** in TeXstudio and press **F5** (*Build & View*).
3. After updating `references.bib`, run **BibTeX (F8)** once, then press **F5** twice (or run `latexmk -pdf main.tex` in terminal).

---

## 3. Where to Start Editing

1. **`thesis-config.tex`** — Enter your thesis title, student name(s) & ID(s), supervisor details, submission semester, and course code. All cover, approval, certification, and appendix headers update automatically.
2. **`frontmatter/`** — Update the body text in `transmittal.tex`, `declaration.tex`, `certification.tex`, `abstract.tex`, and `acknowledgement.tex`.
3. **`chapters/`** — Replace the short 2–3 line section prompts, sample figure (`Figure 3.1`), sample equations (`3.1`–`3.3`), and sample tables (`Table 4.1`, `Table 4.2`) with your research content.
4. **`references.bib`** — Add BibTeX entries and cite them in IEEE format (`\cite{key}`; for multiple sources use separate brackets: `\cite{key1}, \cite{key2}`).
5. **`appendices/`** — Complete the KPA justification tables in `appendix-kpa.tex`, save your Turnitin report (< 25%) as `figures/plagiarism-report.pdf`, and uncomment `\includepdf` in `appendix-plagiarism.tex`.

---

## 4. Key Formatting Standards

- **Margins & Paper:** A4 paper (`1.25 in` left binding margin; `1.0 in` top, right, bottom).
- **Spacing:** Calibrated to match the departmental Word template (`27.6 pt` double-spaced body pitch, `1.5` spacing in Appendix A).
- **Captions:** Figure captions go **below** the image; table captions go **above** the table.
- **Included Examples:**
  - **Figure (`Ch. 3`):** Centered image insertion using `figures/essentials/iubat_cse_logo.jpg`.
  - **Equations (`Ch. 3`):** Inline math and numbered MSE, Accuracy, and F1-Score equations.
  - **Tables (`Ch. 4`):** Basic three-rule `booktabs` table (`Table 4.1`) and multi-column grouped header table using `\cmidrule` (`Table 4.2`).

---

## 5. Important Rules

- **Do NOT delete or rename `figures/essentials/`** (`iubat_cse_logo.jpg`, `iubat_heading.jpg`).
- **Always compile `main.tex`**, never individual chapter files.
- **Do NOT add `\nocite{*}`**—only cited entries from `references.bib` should appear in References.
- Escape special LaTeX characters in prose (`\%`, `\&`, `\_`, `\$`).

---

## 6. Writing a Single-Author Thesis

Leave the second author macros empty in [`thesis-config.tex`](thesis-config.tex):

```latex
\newcommand{\authorB}{}
\newcommand{\authorBID}{}
```

Appendix A updates automatically for one student. In `frontmatter/`, make these four small edits:

| File | Change |
| :--- | :--- |
| `frontmatter/title-page.tex` | `\authorA\ and \authorB` $\rightarrow$ `\authorA` |
| `frontmatter/approval.tex` | `\authorA\ and \authorB` $\rightarrow$ `\authorA` |
| `frontmatter/certification.tex` | `by \authorA{} (\authorAID) and \authorB{} (\authorBID)` $\rightarrow$ `by \authorA{} (\authorAID)` |
| `frontmatter/transmittal.tex`, `frontmatter/declaration.tex` | Remove the second column (`& \rule...`, `& \textbf{\authorB}`, `& ID: \authorBID`) from the signature `tabular` |
