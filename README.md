# Bastet Figures website mockup

![Website](https://img.shields.io/badge/Website-1f6feb?style=flat-square)
![2025](https://img.shields.io/badge/2025-6e7781?style=flat-square)

An early Astro mockup of the Bastet Figures site, a brand that sells 3D STL sculpts and supported figures. It was started for the client as a first look at the home page and navigation.

## What it does

- Shows a full-height home hero with the brand logo and the line "Where the best STLs and supported figures are crafted".
- Uses a dark, gold-accented look, with the dark theme set on the page by default.
- Has a fixed top navigation with Home, Latest models, Coming models, Team, Socials and Contact. The active link is highlighted.
- Only the home page exists so far. The other menu links are placeholders.

## How it was built

| Layer | Choice |
| --- | --- |
| Framework | Astro 5 |
| Styling | Tailwind CSS 4 through the Vite plugin, `clsx` and `tailwind-merge` |
| Formatting | Prettier with the Astro plugin |

The page is built from small Astro components, with a header that marks the current route from the URL. The header shape is cut out of a gradient with a CSS mask image.

```
src/pages/        home page
src/components/   header and hero
src/lib/          class name helper
src/styles/       global Tailwind styles
```

## Run it locally

```bash
pnpm install
pnpm dev
```

Then open http://localhost:4321. Use `pnpm build` to build the site and `pnpm preview` to serve the build.

## Credits

Built by Jonathan Fernández for Bastet Figures.

## Related

- [bastet-landing](https://github.com/jonathanfernandezfm/bastet-landing), the later landing page for the brand.
