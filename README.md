# What to Ask Your Website Company

This is the source for Dave Cross’s [small-business website guide](https://websiteguide.davecross.co.uk/). It publishes free chapters and previews, promotes the complete book on Gumroad and the free companion workbook on Substack, and offers a paid Web Project Sanity Check by email.

## How the site fits together

| Where to look | What it controls |
| --- | --- |
| `index.md` and `*/index.md` | The landing page and individual routes. For example, `goals/index.md` becomes `/goals/`. Introduction, goals and SEO are full articles. Eight chapters are previews with a shared call to action. |
| `_data/navigation.yml` | The masthead link to Dave’s main site and the ordered sidebar. The homepage chapter list and in-article “Coming Up Next” links are maintained separately in Markdown. |
| `_config.yaml` and `CNAME` | Site metadata, Google Analytics, sitemap generation, the custom domain, and the [Minimal Improvements remote theme](https://github.com/davorg/minimal-improvements/releases/tag/v0.6.1). The page defaults select the theme’s `single` layout and the `side` sidebar. The footer contact message and copyright are configured here. |
| `_includes/nav_list` | Local sidebar override that marks the current chapter, including top-level links. It compares the menu URL directly with `page.url`, so trailing slashes matter. |
| `assets/css/main.scss` and `_sass/custom.scss` | Sass entry point and local rules. The entry point loads the theme and its selected skin before the local sidebar highlight. |
| `_includes/paywall.html` | Sales and subscription copy embedded in preview chapters. The include contains Markdown and Kramdown attributes and is rendered as part of the chapter. |
| `assets/images/` | Tracked WebP illustrations. Chapter pages use `header.og_image` for both the opening illustration and the theme’s social metadata. |

The theme generates head metadata and loads Google Analytics. The repository contains no application server, database, JavaScript build step, or test suite.

## Editing and publishing

- For a chapter change, edit the Markdown and preview its rendered headings, lists, images, and calls to action. When adding or moving a chapter, update the homepage list, sidebar, and affected next-chapter links together.
- The book and newsletter links use `https://davecross.co.uk/whattoask` and `https://davecross.co.uk/newsletter`. To change the destination behind either vanity URL, use the main site's redirect configuration. If the book price changes, check the sidebar, preview include, and workbook download page.
- The workbook signup page is `/workbook/`. It sends readers to Substack, where the welcome email supplies the download link. Keep `/wbook-download/` and `/assets/whattoask-workbook.pdf` stable for existing subscribers. The site serves both as public static files. The older guide PDF is also still served from `/assets/pdf/websiteguide2025.pdf`. Both PDFs are committed exports. The repository has no editable source or generation script for either PDF.
- The sanity check page uses a `mailto:` link. It has no booking or payment flow in this repository.

GitHub Pages publishes the root of `main` through the GitHub-managed **pages build and deployment** workflow. Check the workflow run for the relevant commit and then open the changed routes on the custom domain. The domain is served through Cloudflare. [Pages settings](https://github.com/davorg/websiteguide/settings/pages) · [GitHub Actions](https://github.com/davorg/websiteguide/actions)

## Local preview

Run from the repository root with Ruby, Bundler and access to RubyGems and GitHub. The Gemfile supplies Jekyll and its plugins for local builds. GitHub Pages uses its managed build environment. Both fetch the release pinned in `_config.yaml`.

```sh
bundle install
JEKYLL_ENV=production bundle exec jekyll build --config _config.yaml
bundle exec jekyll serve --config _config.yaml
```

Open `http://localhost:4000/` for the interactive preview. A production build includes analytics for inspection in the output. Jekyll writes generated pages to `_site/`.

Before publishing, check the home page, a full chapter such as `/goals/`, and a preview such as `/platform/`. Verify the CSS, sidebar on desktop and mobile, image URLs, and affected links. For workbook changes, test `/workbook/`, `/wbook-download/`, the PDF, and the actual welcome email if its link or instructions changed. For theme or metadata changes, inspect the generated HTML head and `sitemap.xml`. Jekyll can build successfully with broken links and assets.

## Open findings

- A repeatable smoke check for the rendered layout and stylesheet is tracked with the local build setup. [Issue #1](https://github.com/davorg/websiteguide/issues/1)
- The live sitemap and social metadata use HTTP even though the canonical tags use HTTPS. The public homepage also responds over HTTP. [Issue #2](https://github.com/davorg/websiteguide/issues/2)
- The workbook landing page is omitted from the sitemap but its `robots` value does not render as a meta tag. Both PDF URLs appear in the live sitemap. [Issue #3](https://github.com/davorg/websiteguide/issues/3)
- The live home page’s default social image points to a missing PNG. The WebP version exists, and `workbook/index.md` also references the missing PNG. [Issue #4](https://github.com/davorg/websiteguide/issues/4)
- The visible `[cite: 6]` marker in `content/index.md` needs an editorial pass.

## Theme follow-up

The footers on all pages now use Minimal Improvements’ `footer.notice` and `copyright` settings. The remaining sidebar override is a candidate for the theme. Its reusable behavior is marking the top-level or nested link for the current page, including `aria-current="page"`. Once a release supports that, the local template can go away. The blue highlight is site-specific, and the local Sass entry point loads it.
