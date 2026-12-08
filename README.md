# Allen Shamsi — academic website

A small, static Jekyll website with five main navigation items: About, Research,
Publications, Teaching, and the academic CV PDF.

## Local development

Install the dependencies in `Gemfile`, then run:

```sh
bundle install
bundle exec jekyll serve
```

To build without serving:

```sh
bundle exec jekyll build
```

The site uses GitHub Pages-compatible Jekyll plugins (`jekyll-sitemap` and
`jekyll-redirect-from`). It has no application JavaScript, analytics, comments,
external font service, or permanent sidebar.

## Maintaining academic content

- `_pages/about.md`: biography, research interests, and professional links.
- `_pages/research.md`: research themes, dissertation, methods, and SPAN.
- `_data/publications.yml`: published or formally accepted scholarly articles,
  newest first. Keep conference presentations and unpublished work in the CV.
- `_pages/teaching.html`: established teaching experience.
- `_data/navigation.yml`: the five-item main navigation.
- `_layouts/academic.html` and `assets/css/academic.css`: the active layout/style.
- `files/CV_Allen Shamsi.pdf`: the actual academic CV; replace only after review.

Legacy CV, portfolio, and talks URLs redirect to the corresponding current
content. The original 2022 publication record remains available at its existing
URL. Unused theme files remain in source; the active layout does not load them.
Do not add private audit reports, personal records, or unapproved research data
to the public source or generated site.

## Attribution

Adapted from Academic Pages and Minimal Mistakes. The original Michael Rose
MIT license is retained in `LICENSE` and made available in the generated site
at `files/theme-license.txt`. Existing third-party source notices are retained.
