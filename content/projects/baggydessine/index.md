---
title: baggydessine.fr
weight: 3
summary: Le site d’un artiste, avec ses expositions à visiter en 360°.
status: En ligne depuis décembre 2026
tile:
  image: images/screen-visite-desktop.webp
  position: 85% 0%
  alt: La visite guidée 360° de l’exposition Introspection, sur la toile Zombie
facts:
- label: Pour
  value: '[Baggydessine](https://baggydessine.fr/)'
- label: Période
  value: Décembre 2026
- label: Mon rôle
  value: Design et développement
shots:
- image: images/screen-visite-desktop.webp
  kind: wide
  video: images/visite-guidee.mp4
  alt: "La visite guidée sur ordinateur : elle se lance, puis passe de toile en toile avec la fiche de chaque œuvre"
- image: images/screen-baggydessine-phone.webp
  kind: phone
  alt: La page Baggydessine sur téléphone, avec ses chiffres d’audience
choices:
- title: Des pages prêtes avant le JavaScript
  text: Astro génère chaque page au build. Vue ne se charge que sur les blocs interactifs, comme la visite et les livrets ; l’accueil s’affiche sans aucun script.
- title: L’exposition comme si on y était
  text: Une visite 360° de la galerie, guidée de toile en toile, et les livrets d’exposition à feuilleter page par page.
- title: Le contenu dans des fichiers
  text: 'Œuvres, prix et textes vivent dans des fichiers de données : marquer une œuvre vendue, c’est changer une ligne.'
now: Le site est en ligne, servi par nginx dans un conteneur.
tech:
  facts:
  - label: Stack
    value: Astro, Vue 3, Photo Sphere Viewer, three.js, nginx, Podman
  text: 'Le site tournait sur Webflow. Je l’ai migré en Vue 3, redessiné sur un design system à lui, puis passé sous Astro pour servir des pages statiques. Images et polices sont rapatriées du CDN de Webflow et converties en WebP ; une image nginx non-root sert le tout, avec un cache long sur les fichiers versionnés.'
---
Baggydessine réunit trois univers : la marque Clown Art, l’artiste Baggy et ses expositions, le créateur de contenu. Son site tournait sur Webflow ; je l’ai repris entièrement en code.
