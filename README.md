# ADS_course

A small starter repository from an Advanced Data Science (ADS) course. It was used to practice
creating a Quarto document in RStudio and committing it to GitHub.

## Contents

- `firstdoc.qmd` - a minimal Quarto document (HTML output) with one R code chunk that plots the
  built-in `cars` dataset.

## Usage

Requires R and [Quarto](https://quarto.org) (RStudio bundles Quarto).

```sh
quarto render firstdoc.qmd
```

This produces `firstdoc.html` next to the source file.
