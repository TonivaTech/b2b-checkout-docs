# PCP partner documentation

Public integration documentation for Toniva's Partner Checkout Provider.

Start with the [partner documentation site](docs/index.md). The pages are maintained as Markdown and published through GitHub Pages with the [Just the Docs theme](https://just-the-docs.com/), pinned to `v0.12.0`.

## Publish the website

1. Commit and push this repository to `main`.
2. In the GitHub repository, open **Settings > Pages > Build and deployment** and select **GitHub Actions**.
3. Run **Actions > Deploy partner documentation > Run workflow**, or push a change under `docs/`.
4. Open the site URL shown in the successful `github-pages` deployment.

The expected default URL is <https://tonivatech.github.io/b2b-checkout-docs/>. It will only be available after Pages is enabled and deployment succeeds.

The [deployment workflow](.github/workflows/deploy-partner-docs.yml) builds only `docs/`; it does not depend on the checkout application repository or its Node dependencies.

## Update the documentation

Edit the Markdown files in `docs/` and push to `main`. Changes under `docs/` or to the workflow trigger automatic publication. Keep each page's Jekyll front matter, including its `nav_order`, and use relative Markdown links between pages. Theme updates are controlled by the pinned `remote_theme` version in `docs/_config.yml`.

This repository and website are intended to be public. Never add client secrets, access tokens, live checkout URLs, partner-specific configuration, or internal API specifications. The production gateway URL remains pending confirmation in the guide.
