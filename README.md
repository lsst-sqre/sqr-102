[![Website](https://img.shields.io/badge/sqr--102-lsst.io-brightgreen.svg)](https://sqr-102.lsst.io)
[![CI](https://github.com/lsst-sqre/sqr-102/actions/workflows/ci.yaml/badge.svg)](https://github.com/lsst-sqre/sqr-102/actions/workflows/ci.yaml)

# Building from Squareone: SQuaRE's front-end monorepo

## SQR-102

The SQuaRE team builds websites for Rubin Observatory, from single-page technotes to Sphinx-build software documentation websites to React-based applications like the Science Platform homepage (data.lsst.cloud) and the documentation portal (www.lsst.io). To create increased development efficiency and design consistency, we migrated towards a monorepo called Squareone, after the name of the Squareone Science Platform application. The monorepo features a design token package that informs a shared component library, which is the basis for building products like stylesheets for Sphinx themes or whole React applications. This technote reviews the Squareone monorepo, illustrates how it allows for efficient development, and provides a plan for improvements.

**Links:**

- Publication URL: https://sqr-102.lsst.io
- Alternative editions: https://sqr-102.lsst.io/v
- GitHub repository: https://github.com/lsst-sqre/sqr-102
- Build system: https://github.com/lsst-sqre/sqr-102/actions/


## Build this technical note

You can clone this repository and build the technote locally if your system has Python 3.11 or later:

```sh
git clone https://github.com/lsst-sqre/sqr-102
cd sqr-102
make init
make html
```

Repeat the `make html` command to rebuild the technote after making changes.
If you need to delete any intermediate files for a clean build, run `make clean`.

The built technote is located at `_build/html/index.html`.

## Publishing changes to the web

This technote is published to https://sqr-102.lsst.io whenever you push changes to the `main` branch on GitHub.
When you push changes to a another branch, a preview of the technote is published to https://sqr-102.lsst.io/v.

## Editing this technical note

The main content of this technote is in `index.md` (a Markdown file parsed as [CommonMark/MyST](https://myst-parser.readthedocs.io/en/latest/index.html)).
Metadata and configuration is in the `technote.toml` file.
For guidance on creating content and information about specifying metadata and configuration, see the Documenteer documentation: https://documenteer.lsst.io/technotes.
