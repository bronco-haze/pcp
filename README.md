# pcp — static deploy

The `pcp-site/` folder is the whole site. There is no build step and nothing to install.

- **Netlify:** drag `pcp-site/` onto app.netlify.com/drop, or run `npx netlify deploy --prod --dir pcp-site`.
- **Cloudflare Pages:** in the dashboard go to Workers & Pages → Create → Pages → Upload assets → `pcp-site/`, or run `npx wrangler pages deploy pcp-site --project-name pcp`.

`_headers` sets noindex, a strict content security policy, no framing and no referrer. Both hosts apply it automatically. `robots.txt` blocks crawlers.
The app and its data are encrypted inside `index.html`, and the password is not in any file here.
To update, replace `index.html` and redeploy.
