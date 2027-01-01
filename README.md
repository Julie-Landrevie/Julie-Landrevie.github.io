# julie-landrevie.github.io

Portfolio of Julie Landrevie: data, performance and AI applied to football (women's football first).

- **Two entry points**: `#performance` (performance and women's football) and `#data-ia` (data and AI).
- **Two languages**: FR / EN button, or `?lang=en` in the address.
- **Glossary**, record of evidence (each figure points to the file that produces it), null results published.

Links:
- performance: https://julie-landrevie.github.io/?lang=en#performance
- data and AI: https://julie-landrevie.github.io/?lang=en#data-ia
- in French: https://julie-landrevie.github.io/

## Editing the website

The detailed studies are in `build/projets.py` (French and English side by side); the rest of the content (entry points, method, null results, evidence, glossary, background) in `build/contenu.py`; the layout in `build/gabarit.html`.
After a change:

```bash
python3 build/build.py   # rebuilds index.html; the counters are recomputed
```

Adding a project = adding an entry to `PROJETS` in `build/projets.py` (question, figures, sections, visuals, limits, links) and, if needed, lines in `NULS` and `PREUVES` of `build/contenu.py`.

Visual identity: background #f6f1e7, DM Serif Display + Lato, teal #0d8f84, a single rust highlight #cc4a12.
