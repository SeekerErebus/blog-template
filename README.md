# Byte-Sized

A clean, modern blog template built with Astro and Tailwind CSS. Designed for developers and writers who want a fast, readable blog with zero JavaScript frameworks on the client.

![Byte-Sized Screenshot](screenshot-placeholder.png)

<!-- Replace screenshot-placeholder.png with an actual screenshot of the running site -->

## Live Demo

> **Coming soon** -- a live demo link will be added here once deployed.

## Features

- **Astro Content Collections** -- type-safe blog posts with Zod schema validation (title, description, date, author, tags, optional hero image)
- **Tag filtering** -- browse posts by topic with dedicated tag index and per-tag archive pages, with post counts
- **RSS feed** -- auto-generated `/rss.xml` with `@astrojs/rss`, linked in the document head for reader discovery
- **Sitemap** -- auto-generated via `@astrojs/sitemap` for search engine indexing
- **4 sample posts** -- realistic, long-form articles covering TypeScript, Rust, Web Components, and SQLite
- **Reading progress bar** -- fixed progress indicator on article pages that tracks scroll position
- **Estimated reading time** -- displayed on each post card
- **Typography plugin** -- `@tailwindcss/typography` for beautiful prose styling with custom overrides for links, blockquotes, headings, and code
- **Three-font type system** -- DM Sans (UI), Newsreader (body/serif), JetBrains Mono (code) via Google Fonts
- **Custom color palette** -- warm cream background with a verdigris (teal-green) accent and soft ink tones
- **Subtle dot-grid background** -- radial gradient pattern for a distinctive editorial feel
- **Staggered animations** -- fade-in-up entrance animations on post cards and page sections
- **Post card hover effects** -- lift animation with expanding accent bar
- **Open Graph and Twitter cards** -- full social sharing meta tags on every page
- **Sticky header** -- frosted-glass navigation bar with active-page highlighting
- **Newsletter signup section** -- placeholder form in the footer (wire up to your email provider)
- **Responsive design** -- mobile-first layout that works from phones to wide screens
- **Static output** -- pre-rendered HTML, deployable anywhere (Vercel, Netlify, Cloudflare Pages, S3)

## Tech Stack

| Layer       | Technology                                                    |
| ----------- | ------------------------------------------------------------- |
| Framework   | [Astro 5.x](https://astro.build) (static output)             |
| Styling     | [Tailwind CSS 4](https://tailwindcss.com) via `@tailwindcss/vite` |
| Typography  | [@tailwindcss/typography](https://tailwindcss.com/docs/typography-plugin) |
| Content     | Astro Content Collections with Zod schema + glob loader       |
| RSS         | [@astrojs/rss](https://docs.astro.build/en/guides/rss/)      |
| Sitemap     | [@astrojs/sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/) |
| Fonts       | Google Fonts (DM Sans, Newsreader, JetBrains Mono)            |
| Language    | TypeScript (strict mode)                                      |

## Project Structure

```
blog-template/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── BaseHead.astro       # <head> meta, OG tags, fonts
│   │   ├── Header.astro         # Sticky nav with active states
│   │   ├── Footer.astro         # Newsletter CTA + footer links
│   │   └── PostCard.astro       # Card component with hover effects
│   ├── content/
│   │   └── blog/
│   │       ├── building-cli-tools-with-rust.md
│   │       ├── practical-guide-to-typescript-generics.md
│   │       ├── understanding-web-components.md
│   │       └── why-sqlite-is-all-you-need.md
│   ├── layouts/
│   │   ├── BaseLayout.astro     # Shell layout (head, header, footer)
│   │   └── PostLayout.astro     # Article layout with progress bar
│   ├── pages/
│   │   ├── index.astro          # Homepage with post list + tag filter
│   │   ├── about.astro          # About page
│   │   ├── rss.xml.ts           # RSS feed endpoint
│   │   ├── blog/
│   │   │   └── [slug].astro     # Individual post pages
│   │   └── tags/
│   │       ├── index.astro      # All tags with post counts
│   │       └── [tag].astro      # Filtered posts by tag
│   ├── styles/
│   │   └── global.css           # Tailwind 4 theme, animations, prose overrides
│   └── content.config.ts        # Collection schema definition
├── astro.config.mjs
├── tsconfig.json
└── package.json
```

## Quick Start

```bash
# Clone the repository
git clone https://github.com/SeekerErebus/blog-template.git
cd blog-template

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The site will be available at `http://localhost:4321`.

### Commands

| Command           | Action                                      |
| ----------------- | ------------------------------------------- |
| `npm run dev`     | Start dev server at `localhost:4321`         |
| `npm run build`   | Build production site to `./dist/`           |
| `npm run preview` | Preview the production build locally         |

## Adding a New Post

Create a Markdown file in `src/content/blog/`:

```markdown
---
title: "Your Post Title"
description: "A brief summary for cards and meta tags."
date: 2026-02-07
author: "Your Name"
tags: ["web", "javascript"]
heroImage: "/images/optional-hero.jpg"
---

Your article content here. Supports full Markdown with GFM extensions.
```

The post will automatically appear on the homepage, in tag archives, and in the RSS feed.

## Customization

- **Colors** -- edit the `@theme` block in `src/styles/global.css` to change the verdigris accent or ink/cream base colors
- **Fonts** -- swap the Google Fonts URL in `src/components/BaseHead.astro` and update `--font-sans`, `--font-serif`, `--font-mono` in the theme
- **Site metadata** -- update `site` in `astro.config.mjs` and the title/description in `src/pages/index.astro`
- **Newsletter form** -- connect the footer form to Buttondown, ConvertKit, Mailchimp, or any provider
- **Content** -- replace the sample posts in `src/content/blog/` with your own

## Deployment

This template outputs static HTML. Deploy to any static host:

```bash
npm run build
```

The `dist/` directory is ready to deploy. Recommended hosts:

- [Vercel](https://vercel.com) -- `vercel deploy`
- [Netlify](https://netlify.com) -- drag-and-drop or Git integration
- [Cloudflare Pages](https://pages.cloudflare.com) -- Git integration

## License

MIT
