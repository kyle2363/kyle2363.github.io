# Kyle Huang — Portfolio

Personal site built with Jekyll. Plain HTML and CSS, no JavaScript.

## Local preview

Install Ruby and Bundler, then run:

```powershell
bundle install
bundle exec jekyll serve --watch
```

Open `http://localhost:4000`. Production build:

```powershell
$env:JEKYLL_ENV = 'production'
bundle exec jekyll build
```

## Editing

- `_data/projects.yml`: projects. `featured: true` entries get a full write-up; the rest go in the "Smaller projects" list. Images, links, and parts are optional.
- `index.html`: intro, experience, and about.
- `_config.yml`: site URL, email, and social profiles.
- `assets/css/main.css`: all styling, including dark mode.
- `PORTFOLIO_TODO.md`: owner checklist for screenshots, links, verification, and deployment. Not published.

Edit source files, not generated `_site/` output. Deploy through GitHub Pages/Jekyll. Confirm the hosting account and production URL using the checklist before publishing.
