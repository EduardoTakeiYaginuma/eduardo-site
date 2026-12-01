# eduardo-site

Personal site: path, projects and notes. Portuguese is the default language,
English is published under `/en/`.

**Live:** <https://eduardotakeiyaginuma.github.io/eduardo-site/>

## Run locally

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
mkdocs serve          # http://localhost:8000
```

## Publish

```bash
mkdocs gh-deploy      # builds and pushes to the gh-pages branch
```

No GitHub Actions workflow is used: `gh-deploy` pushes the built site directly,
which keeps publishing working with a token that has only the `repo` scope.

## Layout

Translation pairs share a stem, with the language as a suffix — `projetos.md`
is Portuguese, `projetos.en.md` is English. Adding a page means adding both
files and one `nav` entry in `mkdocs.yml`; the English navigation label goes in
the `nav_translations` block of the i18n plugin.

```
mkdocs.yml                  site config, nav, both locales
docs/
  index.md / index.en.md            home
  trajetoria.md / .en.md            timeline
  projetos.md / .en.md              project cards
  sobre.md / .en.md                 about and contact
  aprendizados/                     essays, index plus three pieces
  stylesheets/extra.css             the whole visual identity
```
