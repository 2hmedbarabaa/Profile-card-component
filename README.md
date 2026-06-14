# Frontend Mentor - Profile Card Component Solution

This is a solution to the [Profile card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/profile-card-component-cfS66rV2e). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- My Process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Key Architecture Features](#key-architecture-features)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size (Responsive and fluid scaling from small mobile viewports up to large desktop screens).
- Experience stable and predictable element rendering across all modern web browsers.

### Screenshots

#### Desktop View
![Desktop Design](./design/desktop-design.jpg)

#### Mobile View
![Mobile Design](./design/mobile-design.jpg)

*(Note: Double-check and update these image paths based on your actual project directory structure)*

### Links

- Solution URL: [Add your Frontend Mentor solution URL here]
- Live Site URL: [Add your live site URL here (e.g., GitHub Pages, Netlify, Vercel)]

## My process

### Built with

- Semantic HTML5 markup
- CSS Custom Properties (Variables for clean theme color token management)
- Flexbox Grid Systems (For unified component centering and content distribution)
- Mobile-first responsive development workflows
- Fluid typography and viewport units (`vw`, `vh`) for dynamic background placement

### What I learned

This challenge looks simple on the surface but contains tricky layout mechanics. Solving it provided deep insights into cross-browser visual stability and resilient document flows:

1. **Safe Document Flow vs. Hard Absolute Positioning**: Initially, relying on `position: absolute` for the avatar caused the image to detach from the card container on dynamic screen scales. I overcame this by shifting to a **Safe Document Flow** strategy—keeping the image static and using a calculated negative margin (`margin-top: -50px;`) combined with `align-items: center` on the container. This locks the avatar permanently inside the card matrix regardless of viewport modifications.

2. **Fluid Multi-Layer Background Operations**: Getting the huge decorative background SVGs to sit perfectly without causing horizontal scrolling or shrinking on phone screens was a major hurdle. I resolved this by discarding rigid percentage offsets and utilizing viewport units (`vw`/`vh`) for `background-position`. This lets the background patterns continuously scale and slide in perfect proportion to the browser frame.

3. **Box-Model Clipping with `overflow: hidden`**: To make sure the sharp corners of the upper pattern image didn't bleed over the rounded borders of the main container, I applied `overflow: hidden;` to the `.container`. This creates an automatic clipping mask that maintains the card's smooth corner aesthetics perfectly.

### Key Architecture Features

* **Visual Stability**: By shifting away from fractional percentage jumps, the layout is highly defensive against layout breaking on non-standard device shapes.
* **Component Modularity**: The statistics panel (`.stats`) decouples its flex tracking from the text elements, allowing each content region to render without impacting neighboring baseline heights.