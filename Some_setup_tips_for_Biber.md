# Some setup for Biber
1. Basic setup for Biber:

```latex
\usepackage[colorlinks=true,
            linkcolor=blue,
            filecolor=magenta,
            urlcolor=blue,
            citecolor=blue,
            pdftitle={Comments},
            pdfpagemode=FullScreen,
           ]{hyperref}
\usepackage[strict=true,style=english]{csquotes}
\usepackage[backend=biber,
            style=alphabetic,
            % style=authoryear,
            natbib=true,
            maxbibnames=99,
            sorting=ynt,
            abbreviate=true]{biblatex}
% Options for sorting:
% nty—sorts entries by name, title, year;
% nyt—sorts entries by name, year, title;
% nyvt—sorts entries by name, year, volume, title;
% anyt—sorts entries by alphabetic label, name, year, title;
% anyvt—sorts entries by alphabetic label, name, year, volume, title;
% ynt—sorts entries by year, name, title;
% ydnt—sorts entries by year (descending order), name, title;
% none—no sorting. Entries appear in the order they appear in the text.

\addbibresource{All.bib}
```

2. The following snippet will display some nonstandard field, such as the publisher, for misc entry type:

```latex
\DeclareBibliographyDriver{misc}{%
  \usebibmacro{bibindex}%
  \usebibmacro{begentry}%
  \usebibmacro{author/editor+others/translator+others}%
  \setunit{\labelnamepunct}\newblock
  \usebibmacro{title}%
  \newunit
  \printlist{publisher}  % Explicitly print the publisher
  \newunit
  \usebibmacro{location+date}%
  \newunit
  \usebibmacro{doi+eprint+url}%
  \newunit
  \usebibmacro{addendum+pubstate}%
  \setunit{\bibpagerefpunct}\newblock
  \usebibmacro{pageref}%
  \usebibmacro{finentry}
}

```
which works for
```bibtex
@misc{chen:23:spdes-bib,
  author        = {Le Chen},
  title         = {{SPDEs-Bib}: A Comprehensive Bibliography of Stochastic Partial Differential Equations and Related Topics},
  month         = {nov},
  year          = {2023},
  publisher     = {GitHub \& Zenodo},
  journal       = {GitHub repository},
  doi           = {10.5281/zenodo.10143431},
  url           = {https://doi.org/10.5281/zenodo.10143431}
}
```

3. The following snippet will clear some fields for all entry types:
```latex
\AtEveryBibitem{% Clean up the bibtex rather than editing it
 % \clearfield{doi}
 \clearfield{url}
 \clearfield{issn}
 \clearlist{location}
 \clearfield{month}
 \clearfield{series}

 \ifentrytype{book}{}{% Remove publisher and editor except for books
  % \clearlist{publisher}
  % \clearname{editor}
 }

 \ifentrytype{misc}{% Check if the entry type is misc (miscellaneous)
    \printfield{publisher}% Print the publisher
  }{% If it's not a misc entry, try printing the journal
    \printfield{journal}%
  }
}

```

