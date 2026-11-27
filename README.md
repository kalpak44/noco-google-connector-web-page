# noco-google-connector-web-page

Static landing page, privacy policy and terms of service for the **Google Connector**
NocoBase plugin, served on GitHub Pages at
<https://kalpak44.github.io/noco-google-connector-web-page/>.

The plugin itself has moved to
[kalpak44/deepcraft-nocobase](https://github.com/kalpak44/deepcraft-nocobase/tree/main/plugins/plugin-noco-google-connector)
(`plugins/plugin-noco-google-connector`). This repository now contains only the
website — issues and pull requests about plugin code belong in the new repo.

## Contents

```
site/
  .htmlvalidate.json       markup rules the build enforces
  public/                  everything served at the web root
    index.html             landing page
    privacy.html           privacy policy   (required for Google OAuth verification)
    tos.html               terms of service (required for Google OAuth verification)
    robots.txt
    sitemap.xml
```

The build validates `public/*.html` and fails on malformed markup, so a broken page
is never deployed. `.htmlvalidate.json` turns off three stylistic rules the
existing pages trip on; structural errors stay fatal.

## Local preview

```bash
npx html-validate "site/public/*.html"
python3 -m http.server 8080 --directory site/public
# http://localhost:8080
```

## Deploy

`.github/workflows/publish.yml` validates `site/` on every pull request and every push
to `main` that touches it. A push to `main` deploys `site/public` to GitHub Pages; a pull
request validates and deploys nothing.

## License

MIT
