---
title: baggydessine.fr
weight: 3
summary: An artist’s website, with exhibitions to visit in 360°.
status: Live since December 2026
tile:
  image: images/screen-visite-desktop.webp
  position: 85% 0%
  alt: The guided 360° tour of the Introspection exhibition, on the painting Zombie
facts:
- label: For
  value: '[Baggydessine](https://baggydessine.fr/)'
- label: Period
  value: December 2026
- label: My role
  value: Design and development
shots:
- image: images/screen-visite-desktop.webp
  kind: wide
  video: images/visite-guidee.mp4
  alt: "The guided tour on a computer: it starts, then moves from canvas to canvas with each artwork’s card"
- image: images/screen-baggydessine-phone.webp
  kind: phone
  alt: The Baggydessine page on a phone, with its audience figures
choices:
- title: Pages ready before any JavaScript
  text: Astro renders every page at build time. Vue only loads on the interactive blocks, such as the tour and the booklets; the home page shows without any script.
- title: The exhibition as if you were there
  text: A 360° tour of the gallery, guided from canvas to canvas, and the exhibition booklets to leaf through page by page.
- title: Content in files
  text: 'Artworks, prices and texts live in data files: marking an artwork as sold means changing one line.'
now: The site is live, served by nginx in a container.
tech:
  facts:
  - label: Stack
    value: Astro, Vue 3, Photo Sphere Viewer, three.js, nginx, Podman
  text: 'The site ran on Webflow. I moved it to Vue 3, redesigned it on its own design system, then moved it to Astro to serve static pages. Images and fonts are brought back from the Webflow CDN and converted to WebP; a non-root nginx image serves it all, with long caching on versioned files.'
---
Baggydessine brings three worlds together: the Clown Art brand, the artist Baggy and his exhibitions, and the content creator. His site ran on Webflow; I rebuilt it entirely in code.
