# Brain Image Analysis Unit website

Source of the lab homepage (formerly the DokuWiki at bia.riken.jp), built by GitHub Pages with Jekyll.
Every push to `main` republishes the site within about a minute.

## Common edits

You can edit any file directly on github.com: open it, click the pencil icon, then "Commit changes".

| To change…                    | Edit                                   |
|-------------------------------|----------------------------------------|
| Add a publication             | `_data/publications.yml`               |
| Add a news item               | `_data/news.yml` (Japanese: `_data/news_ja.yml`) |
| Add or remove a member        | `_data/members.yml` (+ photo in `assets/media/members/`) |
| Cover-page gallery            | `_data/covers.yml`                     |
| Sidebar menu                  | `_data/navigation.yml`                 |
| Home page text, alumni        | `index.md` (Japanese: `ja/index.md`)   |
| Other pages                   | `contact.md`, `photos.md`, `members/` |
| Colors, fonts, layout         | `assets/css/bia.css`, `_layouts/default.html` |

Example publication entry (newest first, inside the right year):

```yaml
    - title: "My new paper"
      type: paper            # paper | abstract | preprint
      url: "https://doi.org/..."
      authors: "A. Author, H. Skibbe"
      venue: "In MIDL, 2027"
```

New year: copy the `- year: ...` block structure at the top of the file.

## Adding a page

Create `something.md`:

```markdown
---
title: Something
permalink: /something/
banner: main_page.jpg      # optional wide image under the title bar (path in assets/media/)
---

Normal **Markdown** here. HTML works too. Add CSS classes with `{: .box}` on the line after a paragraph.
```

Then add it to `_data/navigation.yml` if it should appear in the menu.

## Preview locally (optional)

With conda/miniforge (no sudo needed):

```bash
conda create -n jekyll -c conda-forge ruby compilers make   # once
conda activate jekyll && gem install jekyll                 # once
conda activate jekyll && jekyll serve --livereload          # http://localhost:4000
```

## Domain

`bia.riken.jp` is served through a `CNAME` file in this repo plus a DNS CNAME record
(`bia.riken.jp -> brainimageanalysis.github.io`) managed by RIKEN IT.
Old DokuWiki links (`doku.php?id=...`) are redirected by `_includes/legacy-redirect.html`.
