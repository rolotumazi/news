# My Jekyll site

A minimal Jekyll blog using the [`minima`](https://github.com/jekyll/minima) theme,
ready to publish on GitHub Pages.

## Layout

```
.
├── _config.yml          # site-wide settings (title, theme, plugins)
├── _posts/              # published posts, named YYYY-MM-DD-title.md
├── _drafts/             # unpublished drafts (no date in filename)
├── assets/images/       # put images here, reference as /assets/images/foo.png
├── index.md             # home page (lists posts via minima's `home` layout)
├── about.md             # /about/ page
├── Gemfile              # Ruby deps (only used for local preview)
└── .gitignore
```

## Publishing on GitHub Pages

This repo uses a GitHub Actions workflow (`.github/workflows/pages.yml`) to
build and deploy, which gives you build logs and a more flexible toolchain
than GitHub's implicit Jekyll build.

1. Edit `_config.yml`: set `title`, `description`, `author`, `github_username`,
   and `url` to match your GitHub account.
2. Create a GitHub repo:
   - **User site** (URL `https://<username>.github.io/`): name the repo
     `<username>.github.io` exactly.
   - **Project site** (URL `https://<username>.github.io/<repo>/`): name the repo
     whatever you like. You do **not** need to set `baseurl` — the workflow
     injects it from `actions/configure-pages` at build time.
3. Push this directory to the repo's `main` branch.
4. In the repo on GitHub: **Settings → Pages → Build and deployment → Source:
   GitHub Actions**.
5. The workflow runs on every push to `main`. Watch progress under the **Actions**
   tab; the deploy step prints the published URL.

## Local preview (optional)

Requires Ruby 3.x. Not installed on this machine; install via your package
manager or [rbenv](https://github.com/rbenv/rbenv), then:

```bash
bundle install
bundle exec jekyll serve --drafts --livereload
# open http://localhost:4000
```

## Writing a post

Create `_posts/YYYY-MM-DD-my-title.md`:

```markdown
---
layout: post
title: "My title"
date: 2026-05-14 09:00:00 +0000
categories: notes
---

Body in Markdown.
```

The date in the filename **must** be in the past for the post to appear.

## Customisation

- **Theme skin**: change `minima.skin` in `_config.yml` (`auto`, `classic`,
  `dark`, `solarized`, `solarized-dark`).
- **Different theme**: any [GitHub-Pages-supported theme](https://pages.github.com/themes/),
  or use [`remote_theme`](https://github.com/benbalter/jekyll-remote-theme) for others.
- **Custom CSS**: create `assets/main.scss` to override minima styles.
- **Custom domain**: add a `CNAME` file containing your domain, then point DNS
  at GitHub Pages per [the docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
