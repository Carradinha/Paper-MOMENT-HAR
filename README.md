# MOMENT-HAR, EAAI manuscript (Elsevier CAS double-column template)

Build: `latexmk -pdf main.tex`, or open the folder in VSCode with the
LaTeX Workshop extension and save `main.tex` (settings in `.vscode/`).

Files
- `main.tex`: the manuscript
- `references.bib`: bibliography (author-year, cited with `\citep{}` / `\citet{}`)
- `figs/`: figures extracted from the Word draft
- `cas-dc.cls`, `cas-common.sty`, `cas-model2-names.bst`, `thumbnails/`:
  Elsevier els-cas-templates v2.3 (unchanged)
- `main.bbl`: keep it in the submission archive, Elsevier asks for it

To do before submission (marked TODO in main.tex)
- author list, affiliations, ORCIDs
- highlights (3 to 5 bullets, at most 85 characters each)

Labels follow the Word numbering: `sec:3.2.1`, `tab:1`...`tab:9`, `fig:1`...`fig:4`, `eq:1`.
