# SYSPAQ Lab website

Website of SYSPAQ (System Parallel Architecture and Quantum Computing), Department of Computer Science and Engineering, IIIT Sri City.

Live at https://syspaq.github.io

## Files

- `index.html`: the whole site (HTML, CSS and JavaScript in one file)
- `favicon.svg`: browser tab icon
- `README.md`: this file

Fonts (Source Serif 4, Source Sans 3) load from Google Fonts. Nothing else is needed.

## Preview locally

Open `index.html` in any browser.

## Editing content

All lists are plain JavaScript arrays near the bottom of `index.html`:

| What | Array |
|---|---|
| Research areas and their themes | `areas` (each area has a list `th` of themes: title `t`, description `d`, papers `r`) |
| People | `ppl` (name `n`, role `r`, optional homepage link `u`) |
| Publications | `pubs` (year `y`, type `c`, title `t`, authors `a`, venue `v`, optional award `aw`) |
| News | `news` (date `d`, text `t`), newest first |

Publications sort themselves newest first using the year and any month written in the venue text (for example "June 2026").

## Updating the live site

GitHub Pages serves the `main` branch of this repository. After editing, run:

```bash
git add .
git commit -m "Update site"
git push
```

The live site updates within a minute or two.
