Guiding Principles

These are the guiding principles behind pystitcher. When in doubt regarding a change, check here.

## Declarative

Stitching together complex PDFs (For anything simple I'd recommend just using `pdftk`) is not something that happens in one-shot. It is something you tweak and retry till you get it right. Having a declarative approach (where we use Markdown as the input language) makes for a simpler experience where your input is essentially defining the intended PDF structure.

## Good Defaults

The default values should work for majority of the usecases.

## Pure Python

Relying on a dependency such as Java (for pdftk) or ghostscript ends up [causing a ton of issues for users](https://www.google.com/search?q=camelot+ghostscript+stackoverflow+site%3Astackoverflow.com). It is better to avoid such issues by sticking to 100% python.

## Library

pystitcher should act as a generic PDF merging toolkit for other applications.

## Avoid Command Line Arguments

CLI arguments just don't have the flexibility required for complex rules. As an example, see the complex `--rule` flag that [pdfmerge](https://github.com/metaist/pdfmerge) used. pystitcher limits command line flags to the tool's functioning (debug/cleanup etc) instead of configuration.

## Python Support

Don't support [unsupported python releases](https://endoflife.date/python).