# Accurate multislice algorithms for low energy TEM: bachelor thesis

The bachelor thesis of Mathijs van den Doel (Applied Physics, TU Delft, Curious Beams Lab),
written as a MyST site: *Implementation of more accurate multislice algorithms for low energy
TEM: integrating propagator-corrected and fully-corrected methods into open-source simulation
software*. The methods themselves are part of [abTEM](https://github.com/abTEM/abTEM).

## Running it locally

```bash
uv sync
uv run myst start
```

The notebooks are shown with their saved outputs, and the site does not execute them when it
builds. They are computationally heavy (the CBED notebook especially), so run them in
JupyterLab rather than in the browser:

```bash
uv run jupyter lab
```

To run notebook cells from the site itself while it is served locally, start a Jupyter server
in this folder,

```bash
uv run jupyter lab --no-browser --IdentityProvider.token=thesis \
  --ServerApp.allow_origin='http://localhost:3000'
```

and swap `jupyter: true` for the commented `jupyter.server` block in `myst.yml` before
`myst start`. Without it, `jupyter: true` falls back to mybinder.org. On Curvenote, the
`Dockerfile` and `requirements.txt` build the kernel's image instead.

## The PDF

`myst.yml` also exports the thesis as a PDF with the
[TU Delft Typst template](https://github.com/TUD-JB-OS/typst_template), to
`exports/report_typst.pdf`:

```bash
uv run myst build --typst
```

This needs [Typst](https://typst.app) installed. `curvenote submit` builds every export, so the
PDF is downloadable from the published site.

## Deploying

The site is part of the curious-beams venue on Curvenote, in the `theses` collection.

- **Pull requests to `main`** build a preview draft and comment its link on the PR
  (`.github/workflows/draft.yml`).
- **Pushes to `main`** submit a new version of the site (`.github/workflows/submit.yml`).

Both use the curiousbeams organization's `CURVENOTE_TOKEN` secret, so they only run for
branches in this repository, not for pull requests from forks. To submit by hand instead:

```bash
curvenote submit curious-beams --kind thesis --collection theses
```

## Layout

- `content/Index.md`: the title page. `content/Introduction.md` to
  `content/Recommendations.md`: the chapters, each with its own figure and equation numbering
  (`3.1`, `3.2`, …). `content/AdditionalPlots.md`: the appendix.
- `content/notebooks/`: the tutorial notebooks, and `thesis_sourcecode.md`, the source-code
  appendix whose listings the chapters cite as Code 1 to 6.
- `content/images/`, `content/plots/`, `content/figures/`: the theory figures, the result
  plots and the cover. `style/`: the favicon and logos.

## Dependencies

abTEM comes from PyPI; 1.0.10 is the first release with the propagator-corrected and
fully-corrected multislice and backscattering. The writing tools (mystmd) are in the `dev`
group and stay out of the kernel image.

After changing `pyproject.toml`:

```bash
uv lock
uv export --no-dev --emit-index-url --output-file requirements.txt
```
