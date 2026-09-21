# Academic portfolio — Obed Mortey

Source for **[obedmortey.github.io/academic-article-portfolio](https://obedmortey.github.io/academic-article-portfolio/)**,
a one-page portfolio of peer-reviewed research, graduate work and current
projects in pharmacoepidemiology and real-world evidence.

Obed Mortey is a licensed pharmacist (BPharm) and MSc-trained clinical
epidemiologist based in St. John's, Newfoundland and Labrador.
ORCID: [0009-0001-7499-6328](https://orcid.org/0009-0001-7499-6328)

---

## Peer-reviewed publications

**Prevalence and risk factors of the most common multimorbidity among Canadian
adults: an analysis of CLSA data**
Mortey O, Mugford G, Aubrey-Bassler K, Mariathas HH, Odimba U, Gao Z.
*PLOS ONE*. 2025;20(1):e0317688.
<https://doi.org/10.1371/journal.pone.0317688>

> An editorial correction was published on 8 April 2025 restoring the full
> title, the required CLSA funding statement and the acknowledgements section.
> No results or conclusions were affected.
> <https://doi.org/10.1371/journal.pone.0321700>

**Modification effect of polygenic risk scores on the risk of the most common
multimorbidity associated with aging among Canadian adults: an analysis of the
CLSA data**
Mortey O, Mugford G, Aubrey-Bassler K, Mariathas HH, Odimba U, Gao Z.
*Archives of Gerontology and Geriatrics*. 2025;138:105992.
Online 16 August 2025.
<https://doi.org/10.1016/j.archger.2025.105992>

## Master's thesis

**Social, lifestyle, and genetic determinants of multimorbidity clusters in
middle-aged and older Canadian adults: an analysis of the CLSA data**
Mortey O. MSc thesis. St. John's: Memorial University of Newfoundland; 2026.
<https://hdl.handle.net/20.500.14783/15829>

## Current research

Polypharmacy, potentially inappropriate medication use (Beers 2023,
STOPP/START) and frailty in older Canadian adults, using Canadian Longitudinal
Study on Aging data. Analysis in progress; details on the
[site](https://obedmortey.github.io/academic-article-portfolio/#research).

---

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | The entire page. All content lives here. |
| `styles.css` | Design tokens, layout, dark mode and print styles. |
| `README.md` | This file. |

No build step, no dependencies, no JavaScript. To preview changes locally,
open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

### Page structure

`#top` hero · `#publications` · `#research` (work in progress) · `#thesis` ·
`#methods` (methods, tools and data management) · `#citations` · `#about` ·
`#contact`

Section IDs are referenced by the navigation, so renaming one means updating
the `nav` block too.

### Editing notes

- Content and structure: `index.html`.
- Colour, type and spacing: the `:root` custom properties at the top of
  `styles.css`. The dark-mode block near the bottom overrides the same tokens
  under `prefers-color-scheme: dark`; change both or neither.
- The page carries JSON-LD `Person` schema in `<head>` linking ORCID, LinkedIn
  and GitHub. Update it whenever those change — it is what ties the three
  profiles together in search results.

### Pending

Two blocks in `index.html` are deliberately commented out and should be
switched on when the underlying assets exist:

1. **CV download button** (hero) — add `cv.pdf` to this repository first.
2. **Analysis code link** (Current Research) — point it at the polypharmacy
   repository once that repository is public.

---

## Deployment

The site is published with GitHub Pages from the `main` branch, root folder
(`Settings` → `Pages` → Source: *Deploy from a branch*). Pushes to `main` go
live within a minute or two.

## Copyright

Article text and figures remain under the publishers' copyright; this
repository links to the official article pages rather than hosting manuscripts.
Thesis rights are held per Memorial University's deposit agreement. The site
code is free to reuse.

## Contact

<obedkwakumortey.ok@gmail.com> ·
[LinkedIn](https://www.linkedin.com/in/obed-mortey-3b6a1b122) ·
[ORCID](https://orcid.org/0009-0001-7499-6328)
