# Diakosmos

Diakosmos provides a shared TeX style for scientific articles, posters, and slides.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Overview

### Motivation

Authors may present the same research in an article, a poster, and a set of slides. To maintain a consistent visual style across those formats, authors need to reuse choices such as colours and fonts. Each venue can impose its own layout, so authors need to apply the shared style to each document's layout.

### Advantages

Diakosmos supplies the shared style in modules. An author can load the same colour role in an article and a poster, then assign colours to research concepts in each layout. The colour and drawing modules use namespaced commands to identify the shared components.

## Features

- [x] Load namespaced hue values and house colour roles with the `diakosmos-colors` module.
- [x] Select the shared Unicode font policy or its optional Raleway variant with the `diakosmos-fonts` module.
- [x] Write semantic text labels in mathematics with the `diakosmos-type` module.
- [x] Build poster cards with the `diakosmos-cards` module.
- [x] Build lettered figure panels with the `diakosmos-panels` module and bind their colours and fonts to the document's style.
- [x] Set the title block, headings, running heads, summary box and run-in labels of a text document with the `diakosmos-document` module.
- [x] Draw shadows, flow arrows, tapered arrows, page canvases, and three-dimensional axes with the `diakosmos-tikz` module.

## Quick Start

To see the shared page and text colours, install the modules in an isolated TeX tree and compile the sample article. This example requires `l3build` and a TeX distribution with pdfLaTeX, `latexmk`, and the `xcolor` package. Run these commands from a local checkout. The sample compiles from a separate working directory so TeX loads the installed module. The final command prints the path to the PDF.

```sh
checkout=$(pwd)
texmf=$(mktemp -d)
output=$(mktemp -d)
l3build install --texmfhome "$texmf"
(cd "$output" && TEXMFHOME="$texmf" latexmk -pdf "$checkout/tests/colors-pdftex.tex") &&
  printf '%s\n' "$output/colors-pdftex.pdf"
```

The sample uses named roles for the background and text. To load the same colours and use the shared drawing primitives in another document, select the two modules in its preamble. [Sample article](tests/colors-pdftex.tex)

```latex
\usepackage{diakosmos-colors}
\usepackage{diakosmos-tikz}
```

Ktisma can also install the modules from an exact dependency commit.

## Documentation

Select a TeX engine according to the modules in the preamble. The colour, panel, document, and TikZ modules support pdfLaTeX. The font, type, and card modules require LuaLaTeX or XeLaTeX.

Diakosmos supplies the shared roles and visual components. Each project owns its palette for research concepts, venue layouts, point sizes, preambles, icons, and logos. [Module and project responsibilities](docs/architecture/source-boundary.md) · [Origin of the shared hues](docs/architecture/palette-provenance.md)

## Contributing

Use the locked Chromata environment to check that the committed TeX colour layers match the palette records. Use a separate TeX distribution for the package checks to avoid mixing libraries from two Conda environments.

```sh
conda-lock install --name diakosmos-tools conda-lock.yml
conda run -n diakosmos-tools scripts/build-palettes.sh check
scripts/check-package.sh
```

The package check scans the source boundaries and compiles examples against both the checkout and an isolated installation. The package check uses XeLaTeX for the Unicode fixtures by default. Set the environment variable `DIAKOSMOS_UNICODE_ENGINE` to `lualatex` to check LuaLaTeX. Run the combined check when both the locked palette environment and the independent TeX distribution are available.

```sh
conda run -n diakosmos-tools scripts/check.sh
```

After changing a palette record, rebuild both TeX colour layers and check their contents.

```sh
conda run -n diakosmos-tools scripts/build-palettes.sh write
conda run -n diakosmos-tools scripts/build-palettes.sh check
```

## License

[GNU General Public License, version 3 or later](LICENSE)
