# texwork

CLI for scaffolding and building LaTeX homework assignments and reports.

## Install

```sh
uv tool install --editable .
```

## Usage

```sh
# copy the template into ./spce5085/a1/carrico_spce5085_a1.tex
texwork new spce5085/a1

# override the generated filename
texwork new spce5085/a1 -o my_writeup

# scaffold the problem skeletons at creation time too (quotes optional)
texwork new spce5085/a1 4.1, 4.2, 4.4a, 4.8a-b, 4.11i

# build the .tex file in the current directory via docker + pdflatex
texwork build

# build a specific assignment directory, with a custom output name
texwork build spce5085/a1 -o final

# or insert them into an existing assignment later (quotes optional)
texwork problems spce5085/a1 4.1, 4.2, 4.4a, 4.8a-b, 4.11i
```

## Reports

```sh
# scaffold a multi-file report: sections, bibliography, figures
texwork new spce5085/project -t report -o carrico_spce5085_final

# build it (same command as homework)
texwork build spce5085/project
```

Edit the metadata block near the top of the main `.tex` file, then fill in
`sections/`. Red `\TODO{}` notes mark what to write; switch `\showtodostrue` to
`\showtodosfalse` before submitting.

`texwork build` uses `latexmk` with BibTeX for any file containing `\bibliography{}`.
Auxiliary files go in `build/`, and the PDF is copied next to the `.tex`.
