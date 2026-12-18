<div align="center">

# will.dravenstott.com

My personal site. It has my projects and experience, and the background is a WebGL skyline that changes from New York to Boulder to Denver as you scroll.

[![Deploy](https://github.com/wdrav/personal-site/actions/workflows/deploy.yml/badge.svg)](https://github.com/wdrav/personal-site/actions/workflows/deploy.yml)
[![Astro](https://img.shields.io/badge/Astro-5-BC52EE?logo=astro&logoColor=white)](https://astro.build)
[![Three.js](https://img.shields.io/badge/Three.js-r187-000000?logo=threedotjs&logoColor=white)](https://threejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**[Visit the site →](https://will.dravenstott.com)**

<a href="https://will.dravenstott.com"><img src=".github/assets/hero.png" alt="Screenshot of will.dravenstott.com: a WebGL New York skyline at night" width="100%" /></a>

</div>

## Highlights

- **A scene that follows the scroll.** A Three.js scene shows New York's skyline at night, building it up block by block. As you scroll, the skyline breaks apart and the Boulder Flatirons and the Denver Front Range rise up in its place. Each frame is calculated from two values, the intro time and the scroll progress, so scrolling back up puts New York back together.
- **Snapping to sections.** Scrolling works as normal. When you stop scrolling near a section, the page eases the rest of the way onto it, and any new input cancels that. Long sections can be scrolled freely. ([`sectionGlide.ts`](src/scripts/sectionGlide.ts))
- **Accessible.** It follows `prefers-reduced-motion`: the scene jumps between cities instead of animating, and the section snapping is turned off.
- **Small and static.** There's no UI framework. It's Astro components with plain CSS, and the only JavaScript is the scene and a few small scripts.
- **Email is hidden from scrapers.** The email address is only put together when someone clicks it, so it never appears as plain text in the HTML.

## Tech stack

| Area | Tools |
| :-- | :-- |
| Framework | [Astro](https://astro.build) (static output) |
| Graphics | [Three.js](https://threejs.org): instanced meshes, custom shaders, `LineSegments2` |
| Language | TypeScript, CSS |
| Hosting | GitHub Pages with a custom domain |
| CI/CD | GitHub Actions builds and deploys every push to `main` |

## Project structure

```text
src/
├── components/
│   └── SkylineScene.astro   # WebGL background (New York → Boulder → Denver)
├── layouts/
│   └── Layout.astro         # HTML shell, fonts, meta tags
├── pages/
│   ├── index.astro          # Hero and project cards
│   └── experience.astro     # Experience timeline
├── scripts/
│   └── sectionGlide.ts      # Snaps the page onto nearby sections
└── styles/
    └── global.css
public/                      # favicon, resume, social preview image, CNAME
```

## Running locally

Requires Node 20 or later.

```sh
npm install
npm run dev       # http://localhost:4321
npm run build     # production build in ./dist
npm run preview   # serve the production build
```

### Debug parameters

You can pin the background scene to a specific state with URL parameters:

| Param | Effect |
| :-- | :-- |
| `?p=0.5` | Pins scroll progress between 0 (New York) and 1 (Denver), and skips the intro |
| `?t=1.2` | Pins the intro animation at that many seconds |

## Deployment

Every push to `main` runs [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds the site and publishes `dist/` to GitHub Pages at [will.dravenstott.com](https://will.dravenstott.com).

## Contact

[LinkedIn](https://www.linkedin.com/in/wdrav/) · [Resume](https://will.dravenstott.com/resume.pdf) · [Website](https://will.dravenstott.com)

## License

The code is under the [MIT License](LICENSE). The personal content (resume, biographical and project text) isn't covered by it.
