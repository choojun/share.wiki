### Latex and Linux
* Conversion of a .tex document to open document format (RTF): latex2rtf file.tex
* Conversion of a .tex document to open document format (ODT): mk4ht oolatex file.tex
* Some notes:

1. disable hyperref package to prevent odd bug in citation listings
2. input document should be latex-safe, i.e. eps figures
3. need a working java installation
4. commands like \onehalfspacing or begin{singlespace}...end{singlespace} may not work (setspace package) 