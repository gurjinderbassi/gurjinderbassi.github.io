# gurjinderbassi.github.io

Personal site built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages.

## Publish a new article

1. Create `_posts/YYYY-MM-DD-short-title.md`:

   ```markdown
   ---
   title: "Your Title"
   description: "One-line summary shown in article lists and link previews."
   tags: [forecasting]
   math: true        # only if the post uses LaTeX ($...$ or $$...$$)
   ---

   Your content in Markdown...
   ```

2. Put images in `assets/images/` and reference them as `![alt text](/assets/images/file.png)`.
3. Commit and push. The site rebuilds in about a minute.

## List an article published elsewhere (e.g. Towards Data Science)

Add an entry to `_data/articles.yml` with `title`, `url`, `date` and an optional
`description` (there's an example in the file). It appears on the home page and on
/articles/ alongside your own posts, sorted by date, and links to the original.

## Add a project

Add an entry to `_data/projects.yml` (an example is in the file).

## Edit bio, links, tagline

- Bio and focus areas: `index.html`
- Name, tagline, social links, nav: `_config.yml`

## Preview locally (optional)

Requires Ruby 3+ (`brew install ruby`):

```sh
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```
