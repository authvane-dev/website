<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/brand/authvane-lockup-on-dark.svg">
    <img src="public/brand/authvane-lockup-on-light.svg" alt="Authvane" height="72">
  </picture>
</p>

<h3 align="center">The marketing site for Authvane, published at <a href="https://www.authvane.dev">www.authvane.dev</a>.</h3>

This repository holds the source of the Authvane marketing site and blog. The product itself lives in [`authvane-dev/authvane`](https://github.com/authvane-dev/authvane), and the documentation is published at [docs.authvane.dev](https://docs.authvane.dev).

The site is built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com), and served as static assets by Cloudflare Workers.

## Local development

You need Node.js 22.

```bash
npm ci
npm run dev
```

The site runs at http://localhost:4321.

## Commands

1. `npm run dev`: start the development server.
2. `npm run check`: check types and templates.
3. `npm run build`: build the site into `dist/`.
4. `npm run preview`: build the site and serve it with Wrangler, including `_headers` and the 404 page.

## Writing a blog post

1. Add a Markdown or MDX file to `src/content/blog/`. The file name becomes the address: `my-post.md` is published at `/blog/my-post/`.
2. Start the file with this front matter:

   ```yaml
   ---
   title: "Post title"
   description: "One sentence that describes the post."
   pubDate: 2026-12-15
   draft: true
   ---
   ```

3. Remove `draft: true`, or set it to `false`, when the post is ready. Draft posts are left out of the site, the RSS feed and the sitemap.

## Deployment

Every push to `main` is checked, built and deployed to Cloudflare Workers by `.github/workflows/deploy.yml`. Pull requests are checked and built but not deployed. The workflow needs two repository secrets: `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

## License

The source code of this site is licensed under the [MIT License](LICENSE). The Authvane name, logo and brand assets under `public/brand/`, `public/og/` and `public/favicon*`, and the blog posts under `src/content/blog/`, are not covered by this license.
