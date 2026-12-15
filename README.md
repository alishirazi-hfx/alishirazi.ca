# alishirazi.ca

Personal academic website of Ali Shirazi, built with [Hugo](https://gohugo.io) and the
[Wowchemy](https://wowchemy.com) Academic theme. Netlify publishes it automatically on every push to `master`.

## Where things are

| What | File |
| --- | --- |
| Bio, photo, contact links | `content/authors/admin/_index.md`, `avatar.jpeg` |
| News | `content/home/news.md` |
| Teaching | `content/home/teaching.md` |
| Papers (one folder each) | `content/publication/<paper>/index.md` |
| CV (linked from the menu) | `static/uploads/CV.pdf` |
| Menu | `config/_default/menus.yaml` |
| Site settings, font, colours | `config/_default/params.yaml`, `data/fonts/`, `data/themes/hec.toml` |
| Style tweaks | `assets/scss/custom.scss` |
| Theme overrides (paper cards, About, footer, section headings) | `layouts/partials/` |
| Redirects (co-author links, old URLs) | `netlify.toml` |

### Paper front matter extras

Besides the theme's usual fields, paper cards read:

- `award` and `award_url`: badge under the title, linking to the announcement.
- `presentations`: a list of `event` and `year`. Only venues from the paper's `date` year onward are shown.

## Preview locally

Needs Hugo **0.81.0 extended** (the version Netlify uses, set in `netlify.toml`), then run:

```sh
./view.sh
```

The Wowchemy modules are pinned in `go.mod`. Don't update them without also updating the Hugo version.
