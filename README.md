# blog

Markdown content for https://blog.saitej.me. Open this folder as an Obsidian vault.

Every push to `main` runs `.github/workflows/notify.yml`, which dispatches a `blog-updated` event to
[`saitejdandge/blog-website`](https://github.com/saitejdandge/blog-website). That repo checks this one
out into `content/`, builds it with Quartz and deploys to GitHub Pages.

Requires the repository secret `WEBSITE_DISPATCH_TOKEN` (fine-grained PAT, Contents: read and write on `blog-website`).
