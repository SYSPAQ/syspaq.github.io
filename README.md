# SYSPAQ Lab website

Website of SYSPAQ (System Parallel Architecture and Quantum Computing), Department of Computer Science and Engineering, IIIT Sri City.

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
| Research areas | `areas` |
| Research themes | `themes` |
| People | `ppl` (name `n`, role `r`, optional homepage link `u`) |
| Publications | `pubs` (year `y`, type `c`, title `t`, authors `a`, venue `v`, optional award `aw`) |
| News | `news` (date `d`, text `t`) |

Publications sort themselves newest first using the year and any month written in the venue text (for example "June 2026").

## Publish on GitHub Pages

1. Create a repository (for example `syspaq`) and upload these files to its root.
2. In the repository, open Settings, then Pages, and set the source to the `main` branch, root folder.
3. The site appears at `https://<username>.github.io/syspaq/`.
