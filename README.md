# Data Architecture & AI Insights — Technical Blog 🧠⚙️

Repository for the **Data Architecture & AI Insights** technical blog, published at [marcos-data-engineer.github.io/blog](https://marcos-data-engineer.github.io/blog/).

Topics cover Data Engineering, Enterprise Linux, Private AI (`llama.cpp`), B2B workflow automation (`n8n`, Docker, Python RPA), and modern software engineering practices.

## Technologies

- **Static Site Generator:** [Jekyll](https://jekyllrb.com/)
- **Theme:** [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy)
- **Hosting & CI/CD:** GitHub Pages automated via GitHub Actions.

## Features

- SEO optimization with `jekyll-seo-tag` and `jekyll-sitemap`.
- GitHub-backed comments via Utterances.
- `Schema.org` structured data for articles, author, and organization.
- RSS feed, client-side search, and category/tag navigation.

## Repository Structure

- `_posts/`: Markdown articles.
- `_data/`: Language, contact, and sharing settings.
- `_includes/`: Reusable HTML components and structured metadata.
- `_layouts/`: Page and post templates.
- `_tabs/`: Site navigation pages.
- `assets/`: Images, icons, stylesheets, and scripts.
- `_config.yml`: Main Jekyll configuration.

## Run Locally

Requirements: Ruby, Bundler, Node.js, and `npm`.

```bash
bundle install
npm install
bundle exec jekyll serve
```

Open `http://localhost:4000/blog/`. Run `npm run build` before starting Jekyll if you modify JavaScript assets.

## Author

Created and maintained by **Marcos Vasconcellos de Andrade** in Brasília, Brazil.

> Public URL and baseurl are configured in `_config.yml`. Keep them aligned with the GitHub Pages domain so canonical URLs and sitemaps remain consistent.
