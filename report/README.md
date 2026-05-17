# Job Intelligent — Academic Report (LaTeX)

This folder contains the LaTeX source of the professional project report.

## Structure

```
report/
├── main.tex              # Master file (compile this one)
├── references.bib        # Bibliography
├── sections/             # All chapters as separate .tex files
├── figures/              # Place screenshots here (PNG/JPG/PDF)
└── tables/               # Reserved for external table fragments
```

## Compile

From `report/`:

```powershell
pdflatex main.tex
bibtex   main
pdflatex main.tex
pdflatex main.tex
```

Or, with latexmk:

```powershell
latexmk -pdf main.tex
```

## Adding screenshots

All figures are placeholders using the helper `\placeholderfig{name}{caption}{label}`.

1. Save your image as `figures/<name>.png` using the exact filename shown inside the placeholder.
2. Replace the `\placeholderfig{...}` line in the section file with:

```tex
\begin{figure}[H]
  \centering
  \includegraphics[width=0.85\textwidth]{<name>}
  \caption{...}
  \label{fig:...}
\end{figure}
```

See Appendix B inside the report for the full inventory of expected filenames.

## Requirements

- A modern TeX distribution (TeX Live 2022+, MiKTeX, or MacTeX).
- Packages used: `geometry`, `graphicx`, `booktabs`, `tabularx`, `longtable`, `xcolor`,
  `tcolorbox`, `fancyhdr`, `titlesec`, `listings`, `hyperref`, `caption`, `biblatex`,
  `amsmath`, `microtype`, `babel`, `setspace`, `subcaption`.
- BibTeX (or biber if you switch the `biblatex` backend).
