<div align="center">

# Branding Agency

### Single-page creative agency site with a draggable work slider and a custom cursor

A one-page agency landing built with HTML, SCSS and jQuery. A dark intro screen opens into a yellow "Our work" view with a draggable case-study slider that tilts as you drag.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![SCSS](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white)](https://sass-lang.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![jQuery](https://img.shields.io/badge/jQuery-3.6.1-0769AD?logo=jquery&logoColor=white)](https://jquery.com)
<br>
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=github&logoColor=white)](https://eslamraafat1.github.io/Branding-Agency/)

**[Live demo](https://eslamraafat1.github.io/Branding-Agency/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="The yellow 'Our work' view with the draggable case-study slider" width="100%">

</div>

<table>
  <tr>
    <td width="35%"><img src="docs/screenshots/mobile.jpg" alt="Intro screen on an iPhone 13 viewport"></td>
    <td width="65%"><sub>The page opens on a dark intro screen ("We are an Independent Creative Advertising &amp; Branding Agency"). Clicking the arrow, or scrolling down once the intro has finished, reveals the work slider shown above.</sub></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13), intro screen</sub></td>
    <td align="center"><sub>Desktop: work slider (1440 × 900)</sub></td>
  </tr>
</table>

---

## Overview

A **practice project** from my 2023 front-end training, focused on interaction and animation with plain JavaScript/jQuery and on writing styles in SCSS.

It recreates a creative-agency portfolio concept from CodePen: the logos, case-study images and the Hurme font are loaded from CodePen's asset CDN (`s.cdpn.io`), and the case studies (My Protein, Nike Air Max, Apple Watch, Jade Teriyaki) are placeholder content. It is not an agency's real website.

What I practised:

- Coordinating several animation states (intro → work slider → expanded case study) with CSS classes, `clip-path` transitions and keyframes.
- Drag handling with mouse events, snapping to the nearest slide and measuring pointer speed.
- Building a reusable custom-cursor function driven by a settings object.
- Organising styles with SCSS variables, nesting and keyframes, compiled to CSS.

## Features

### Intro screen
- Dark landing screen with the agency logo, an animated rule and a headline in the brand yellow.
- A muted, autoplaying YouTube video is embedded as a full-screen background behind the intro.
- The arrow (or a scroll-wheel move after the 2.5 s intro) reveals the work view with a `clip-path` wipe.

### Work slider
- Four case-study slides with a number, title, category tags and a **View case study** button.
- **Drag to browse.** Dragging past 160 px snaps to the next or previous slide; shorter drags snap back.
- Slides **tilt in 3D** (`rotateY`) based on how fast and in which direction the pointer moves while dragging.
- The active slide's overlay and text fade while it is being dragged.
- **View case study** expands the slide into a full-width view; the back arrow returns to the slider.

### Custom cursor
- `dynamicCursor()` creates a cursor that follows the pointer with an eased transition and hides after 4 s of inactivity.
- It grows and shows an icon when hovering over elements with the `trigger` or `slider_inner` classes.

## Tech stack

| Layer | Tools |
| --- | --- |
| Markup | HTML5, single page (`index.html`) |
| Styling | SCSS (`style.scss`) compiled to `style.css` with a source map |
| Scripting | JavaScript + jQuery 3.6.1 (`index.js`) |
| Also linked | Bootstrap 5.2.0 CSS/JS bundle (the layout itself does not use Bootstrap classes) |
| Assets | Images, logos and the Hurme font from CodePen's asset CDN; Line Awesome icons |
| Hosting | GitHub Pages |

## SCSS architecture

The styles are written in a single SCSS entry file and compiled to plain CSS:

- **`style.scss`** (about 640 lines) is the entry point:
  - **Variables:** `$blue` (`#07101d`, the dark background), `$yellow` (`#ffdc25`, the brand colour) and `$globalPadding`, plus a local `$hamburgerPartHeight`.
  - **Nesting** that mirrors the BEM-style markup (`.portfolio_home__header`, `.slider_inner__slide`, …), with state classes such as `.in`, `.out`, `.clicked` and `.expand` that `index.js` toggles.
  - **Keyframes** for every animation: `sliderIn`, `fade`, `fadeOut`, `fadeInVid`, `hr`, `hrOut` and `spark`.
  - The `@font-face` declaration for the Hurme font.
- **`_header.scss`** is a partial that is not imported yet.
- **`style.css`** and **`style.css.map`** are the compiled output that `index.html` links to.

## Project structure

```text
.
├── index.html             # the whole page: intro, work view, slider
├── index.js               # intro/slider logic, drag + snap, tilt, custom cursor
├── style.scss             # SCSS source (variables, nesting, keyframes)
├── _header.scss           # partial (not imported)
├── style.css              # compiled CSS
├── style.css.map          # source map
├── bootstrap.min.css      # Bootstrap 5.2.0
├── bootstrap.bundle.min.js
├── jquery-3.6.1.min.js
├── photo/                 # stock images (not referenced by the page)
└── docs/screenshots/      # README images
```

## Getting started

No build step is needed to run it; the compiled `style.css` is committed.

```bash
git clone https://github.com/Eslamraafat1/Branding-Agency.git
cd Branding-Agency
npx serve .        # or open index.html in a browser
```

To change the styles, edit `style.scss` and recompile it, for example with the Sass CLI:

```bash
npx sass style.scss style.css --watch
```

## Deployment

The site is served by **GitHub Pages** from the default branch: [eslamraafat1.github.io/Branding-Agency](https://eslamraafat1.github.io/Branding-Agency/).

## Known limitations

- The layout is desktop-first and has no media queries, so the slider is not adapted to small screens.
- The YouTube video used as the intro background is no longer available, so the iframe shows YouTube's "Video unavailable" message.
- Images and the font depend on CodePen's CDN being reachable.

## Author

**Eslam Raafat** — Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
