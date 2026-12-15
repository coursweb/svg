---
layout: page
title: Vocabulaire
permalink: vocabulaire.html
---

## Vocabulaire du SVG

Un peu comme le HTML, le format SVG comporte toute une série de "balises". Il en existe plusieurs dizaines ([voir la liste](https://developer.mozilla.org/fr/docs/Web/SVG/Element)).

### Formes basiques

Voici quelques balises qui permettent de représenter des formes basiques: 

- les rectangles : `<rect/>`
- les cercles  et les ellipses : `<circle/>` et `<ellipse/>`
- les lignes : `<line/>`
- les polygones : `<polygon/>`

Chacun de ces éléments possède des attributs nécessaires pour le positionnement.

**Les rectangles** : on utilise la balise `<rect>` qui a quatre attributs: 

- `x` et `y` pour la position d'origine.
- `width` qui  donne la longueur.
- `height` qui donne la hauteur.

Exemple: `<rect x="10" y="10" width="80" height="50"/>`

Résultat:

<svg width="100" height="100" viewBox="0 0 100 100" fill="none" stroke="blue" stroke-width="4">
  <rect x="10" y="10" width="80" height="50"/>
</svg>

**Les cercles** : on utilise la balise `<circle>` qui a trois attributs: 

- `cx` et `cy` donne la position du centre du cercle.
- `r` est le rayon.

Exemple: `<circle cx="50" cy="50" r="50"/>`

Résultat:

<svg width="100" height="100" viewBox="0 0 100 100" fill="none" stroke="blue" stroke-width="10">
  <circle cx="50" cy="50" r="40"/>
</svg>

