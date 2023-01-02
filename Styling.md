As I explained in the README, Hydra is so named because it is a multi-headed component library, not a headless one.

Hydra uses plain CSS files for styling. This gives you a lot of flexibility. Namely:

- You can choose to import or not import the default styles (maintained under [`packages/styles` in this repo](https://github.com/xplato/hydra/tree/main/packages/styles))
- You can fork and rebuild the default styles as you see fit (modify the SCSS, run `yarn build:styles`, take `dist/hydra.css`)
- You can completely rewrite all styles if your project requires that.

The use of CSS has a few implications. Most importantly: there is absolutely no styling done by JavaScript. The only exceptions are inner component elements that require runtime calculations (but these are not used directly; for all purposes, Hydra is CSS-only).

This also implies that no style customization can be done with JavaScript, global or otherwise. This may be a deal breaker, but Hydra prioritizes performance above everything. Piping styling calculations through the JavaScript runtime is fine for a few things, but when you work on the level of libraries or highly complex websites, that runtime overhead adds visible calculation delays (even on top-of-the-line hardware), which, to me, is beyond unacceptable.

---

Hydra is still in development. This document will later be updated when I have more literature on how the customization can be done.