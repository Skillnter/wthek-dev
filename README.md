# WTHek documentation site (`wthek-dev`)

The documentation site for `http-error-kit`, `http-response-status-code` and the `@wthek` packages: a quick start with `@wthek/cli`, a live error response playground, the recipe builder, an HTTP status code explorer, setup for AI coding agents, and the package list.

---

## How it works

The page is static: `index.html` plus two generated files, served by GitHub Pages.

- **`data/site-data.js`**: the recipes and editor rules, the status codes, and every package's version and description. `scripts/build-data.mjs` builds it from the published packages: recipes from `@wthek/mcp` (the same ones `npx @wthek/cli init` writes), rules from `@wthek/cli`, status codes from `http-response-status-code` and `http-error-kit`, and versions from the npm registry.
- **`vendor/http-error-kit.js`**: `http-error-kit` itself, bundled for the browser. The playground calls it, so every response it shows is the library's real output.

Nothing on the page is copied by hand from the packages, so it can't drift from them.

## Updating

After a release, rebuild the data:

```console
npm install
npm run build
```

The deploy workflow runs the same build on every push to `main`, so the site always shows what is on npm.

---

## License

MIT © [Himanshu Bansal](https://github.com/Skillnter)
