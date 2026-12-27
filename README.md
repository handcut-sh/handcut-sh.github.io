# Handcut Website

The brand portal for [**Handcut**](https://handcut-sh.github.io/) — fast, native desktop tools for Windows, WSL, macOS, and Linux.

Built with Astro, Tailwind CSS v4, and [`@handcut/site-kit`](https://github.com/handcut-sh/site-kit).

## Develop

```sh
bun install
bun run dev
```

## Build & Deploy

Pushes to `main` automatically build and deploy to `https://handcut-sh.github.io/` via `.github/workflows/pages.yml`.

## Adding a new product

Products listed on the portal come from `src/lib/products.ts` in [`handcut-sh/site-kit`](https://github.com/handcut-sh/site-kit). After updating `site-kit`, refresh the lockfile here:

```sh
bun update @handcut/site-kit
```

## License

[MIT](LICENSE)
