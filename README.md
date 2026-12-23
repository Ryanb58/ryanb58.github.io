A Simple Website Builder
------------------------

This is a website generator with support for pages, blog posts, and tag listings.

You write your content in markdown files and tag them with headers.

Configuration options are located in the `config.toml` file.

Keep previous public paths in each Markdown file's YAML frontmatter, oldest
first. When renaming a published post or page, append its previous path:

```yaml
url_history:
  - /2026/12/23/2026-12-23-business-strategy-for-dummies/
```

The build redirects each path directly to the current URL and omits redirects
from the sitemap. Keep this list with the Markdown when moving the site.


#### Requirements:

- [X] Write content in markdown
- [X] Control the URL structure for each post.
- [X] Generate a clickable list of blog posts.
- [X] Theme able?
- [ ] Generate a list of posts that share a specific tag.
- [ ] Configure main navigation via a file.


#### Sources:
https://dev.to/ritza/create-a-static-site-generator-with-python-and-replit-4bh6

## Using `uv`.

```
uv sync
uv run build.py
uv run python -m http.server -d docs/
```
