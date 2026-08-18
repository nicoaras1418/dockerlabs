# AGENTS.md

## Cursor Cloud specific instructions

This repository is the **DockerLabs** documentation site — a static
[Jekyll](https://jekyllrb.com/) site built with the `github-pages` gem and the
`jekyll-theme-cayman` theme. There is no application backend; the "product" is
the rendered docs site.

### Toolchain
- Ruby (3.2, from apt) and Bundler are already provisioned in the environment.
- Gems install into `vendor/bundle` (see `.bundle/config`, `BUNDLE_PATH`).
- The update script runs `bundle install` on startup, so dependencies are ready.

### Run / build / lint
- Serve locally (dev server with live reload):
  `bundle exec jekyll serve --host 0.0.0.0 --port 4000`
- One-off build: `bundle exec jekyll build` (output goes to `_site/`).
- Link/HTML check (dev dependency; hits the network for external links, so it
  can be slow/flaky): `bundle exec htmlproofer ./_site`.
- `rubocop` is present as a dev dependency but there is essentially no Ruby app
  code to lint — this is a content repo.

### Non-obvious gotchas
- `_site/` (the built output) is **committed** to the repo. Running a build
  regenerates many files under `_site/`; do **not** commit that regenerated
  output. After building, restore it with `git checkout -- _site` and clean
  stray files with `git clean -fdq _site .sass-cache`. Also do not commit
  `vendor/bundle/`.
- There is no `index.html`/`index.md` at the site root (only `index.rst`, which
  Jekyll does not convert), so the dev server shows a WEBrick **directory
  listing** at `/`. This is expected, not a broken build. Individual content
  pages (e.g. `/beginners/...`) render normally.
- Jekyll ignores any file or directory whose name starts with `_` or `.`, so a
  new top-level Markdown page must not be prefixed with an underscore.
- The committed `Gemfile.lock` was refreshed for Ruby 3.2: the previously pinned
  `nokogiri 1.13.6` has no precompiled binary for Ruby 3.2, which breaks
  `bundle install`. If a fresh checkout still has the old lock, run
  `bundle update` to re-resolve.
