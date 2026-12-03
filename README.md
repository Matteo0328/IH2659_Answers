# LaTeX template

Richiede una distribuzione LaTeX, latexmk, biber e l'estensione LaTeX Workshop di VS Code.

- `main.tex`: preambolo e struttura
- `sections/`: sezioni del documento
- `figures/`: immagini
- `references.bib`: bibliografia (biblatex, stile IEEE, backend biber)

Compilazione: salva in VS Code, oppure esegui `latexmk main.tex`.
Il PDF viene creato in `build/`.
