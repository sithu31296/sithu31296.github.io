# sithu31296.github.io

Personal academic website, live at <https://sithu31296.github.io/>.

GitHub Pages builds the page automatically with Jekyll. **All content is in the `_data/` folder.** You edit a YAML file, push, and the site updates in about a minute. No local build step is needed.

## Where to edit what

| To change…                                  | Edit                         |
|---------------------------------------------|------------------------------|
| Name, tagline, photo, email, contact links  | `_data/profile.yml`          |
| News & updates                              | `_data/news.yml`             |
| Research interest cards                     | `_data/research.yml`         |
| Publications                                | `_data/publications.yml`     |
| Academic background (PhD, M.S., …)          | `_data/background.yml`       |
| Reviewing / service venues                  | `_data/service.yml`          |
| Colours, fonts, spacing                     | `assets/styles.css` (variables at the top) |
| Page structure (rarely needed)              | `index.html`                 |

Each data file has comments at the top explaining every field.

## Common tasks

**Add a news item.** Add this at the top of `_data/news.yml`:

```yaml
- date: "2027"
  text: "[NewPaper](https://example.com) accepted to CVPR 2027."
```

Keep it to one short line. The `[name](link)` part is optional. Keep the quotes around the text.

Only the newest 5 items are shown. Older ones fold behind a "Show older updates" button automatically. To change the number, edit `news_shown` in `_config.yml`.

**Add a publication.**

1. Put the teaser image or GIF in `assets/images/`.
2. Add a block at the top of `_data/publications.yml`:

```yaml
- title: "NewPaper: A Great Title"
  venue: CVPR 2027
  year: 2027
  badge: Highlight                # optional
  award: Best Paper Award         # optional, gold label
  image: assets/images/newpaper.gif
  image_alt: Short description of the image
  authors: Sithu Aung, Co Author, Another Author
  description: One or two sentences.
  tags: [3D Vision, Reconstruction]
  links:
    - { label: Paper, url: "https://arxiv.org/abs/..." }
    - { label: Code, url: "https://github.com/..." }
```

Several things update on their own:

- Your name is made bold in author lists.
- The "N papers" counter updates.
- A `badge` (Oral, Highlight, …) shows as a blue pill next to the venue. An `award` shows a gold label with a trophy icon above the title.
- Link buttons get a matching icon from their label: Paper, arXiv, PDF, Code, GitHub, Project, Website, Demo, Video, Talk, Slides, Poster, Dataset or Scholar. Any other label gets an arrow icon (see `_includes/link-icon.html`).

**Add a reviewing venue.** Add a line to `_data/service.yml`:

```yaml
  - { venue: ICLR, year: 2027 }
```

## Publish

```bash
git add -A
git commit -m "Update website"
git push
```

After pushing, you can follow the build under the repository's **Actions** tab. If a build fails, it's almost always a YAML formatting mistake. Check the indentation, and put text that contains `:` inside quotes.

## YAML tips

- Indentation uses spaces, never tabs. Keep new entries aligned with the existing ones.
- Put a value in quotes if it contains `:` or `#`, or starts with `*`, `[` or `{`.
- In `background.yml`, Markdown links work: `[text](https://url)`.

## Preview locally (optional)

This needs Ruby installed:

```bash
gem install jekyll
jekyll serve
```

Then open <http://localhost:4000>.

## Layout

```
_config.yml          Jekyll settings
_data/               ← all site content
_includes/icon.html       icons for the research cards
_includes/link-icon.html  icons for buttons and links
index.html           page template
assets/              styles.css, main.js, fonts, images
mvpocc/              MVPOcc project page (separate, static)
```
