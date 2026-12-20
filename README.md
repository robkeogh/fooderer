# fooderer.com

Static site for fooderer.com, hosted on Cloudflare Pages.

- No build step. Cloudflare Pages settings: Framework preset "None", build command empty, output directory "/".
- Every page is plain HTML. Shared header/footer styles are in `site.css`.
- `_redirects` maps old WordPress addresses to the new pages. `_headers` sets basic security and image caching.
- Forms come from HubSpot (embed code pasted into `profile-setup/index.html` and `contact-fooderer/index.html`).
- Boxes with a dashed orange border are to-dos: replace them before launch.
