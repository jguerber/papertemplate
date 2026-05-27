# Quarto manuscript template

Pdf output is to have a nicely formatted version, .docx is for sharing with normal people, and html output is more practical for copy/pasting (and allows to have some word count data even if using fancy LaTeX disables wordcount for pdf).

The main manuscript is in `index.qmd`, supporting information in `supporting_information.qmd`. Cross-references do not work between the two but having two Quarto documents avoids dealing with [separate reference lists](https://www.andrewheiss.com/blog/2023/12/11/separate-bibliographies-quarto). By default, the SI does not inherit settings from `_quarto.yml`, but including it in the `notebooks` yml entry would do so.

## HTML

Wordcount is enabled on this format only because I found that this generates the least amount of other issues

## docx

See the style reference document in `./docx`. To change the styles, render the `.qmd` file, modify the themes there with the Word theme editor, and replace `style_reference_selected.docx` or change the relevant yml entry.

## pdf

Some TeX defaults in `tex/setup.tex`. Can be completed to include more packages, tweak some stuff (e.g. title formating with titlesec). Custom math commands will be rendered only in pdf.

## Reference handling

I recommend using the "VSCode Zotero" extension. If adding references to the SI, check in the extension popup that they are added to the right .bib file. Rstudio users can use the citr addin for a similar experience.

Citation and bibliography style can be edited by choosing another .csl file in the [Zotero Styles repository](https://www.zotero.org/styles).