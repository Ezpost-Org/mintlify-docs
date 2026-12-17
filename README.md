# SmartSend API docs

Source for [docs.smartsend.co.il](https://docs.smartsend.co.il), built with [Mintlify](https://mintlify.com).
The site is bilingual: English pages live in `en/`, Hebrew pages in `he/` (RTL). Navigation and site settings are in `docs.json`.
See `AGENTS.md` for terminology and content rules.

## Local preview

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) (Node 22, not 25) and run it where `docs.json` is:

```
npm i -g mint
mint dev
```

The preview runs at `http://localhost:3000`.

Before pushing, run the same checks as CI:

```
node scripts/update-member-docs.mjs --check
mint validate
mint broken-links
```

## Publishing

Merge or push to `main`. The Mintlify GitHub app deploys `main` to docs.smartsend.co.il automatically, usually within a few minutes. There is no manual deploy step.

The **Docs** GitHub Actions workflow (`.github/workflows/docs.yml`) runs the checks above on every pull request and every push to `main`. A red run means the docs have a broken page or link: fix it before merging.

If a push to `main` does not show up on the site, check **Git settings** in the Mintlify dashboard (`app.mintlify.com/settings/project/git-settings`): the repository must be `Ezpost-Org/mintlify-docs`, branch `main`, and the Mintlify GitHub app must be installed on the Ezpost-Org organization with access to this repository.
