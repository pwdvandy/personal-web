# Personal web

Tomas Boda's personal portfolio with a CV page. The design goals are clean layout, smooth animation and a few playful interactions. The design is still in research, so treat current fonts and copy as placeholders.

## Stack

- Astro 7, static output only. No SSR, no UI framework.
- Plain CSS with native nesting and custom properties. No Sass, no Tailwind.
- GSAP for animation that CSS can't handle.
- Hosting will be Cloudflare Pages (free tier). The only paid item is the domain.

## Layout

- `src/layouts/Base.astro` is the HTML shell every page uses. It takes `title` and `description` props.
- `src/styles/global.css` holds design tokens, the reset and page transitions. Import it only through `Base.astro`.
- `src/pages/` has one file per route.
- Component styles go in the component's own `<style>` block. Astro scopes them.

## Rules

- The palette is black, white and gray only: `--bg`, `--fg` and `--muted` in `global.css`. No accent colors.
- Keep JavaScript off the page unless it does something CSS can't. Reach for native CSS first: `@view-transition`, `animation-timeline`, `@starting-style`.
- Wrap every GSAP animation in `gsap.matchMedia().add('(prefers-reduced-motion: no-preference)', ...)`. The reduced-motion block in `global.css` covers CSS animation.
- Content must stay readable with JavaScript turned off. GSAP animates in from the final state, so elements never start hidden in the HTML.
- Don't add dependencies for things a few lines of code can do.
- Commit messages follow Conventional Commits: `feat:`, `fix:`, `style:`, `refactor:`, `docs:`, `chore:`. Lowercase, imperative, no trailing period. No `Co-Authored-By` or other attribution trailers.

## Commands

```
npm run dev       # dev server on localhost:4321
npm run build     # static build into dist/
npm run preview   # serve dist/
```

When starting the dev server as an agent, use background mode: `astro dev --background`. Manage it with `astro dev stop`, `astro dev status` and `astro dev logs`.

## Docs

https://docs.astro.build. Read the routing, components, content collections and styling guides before working in those areas.
