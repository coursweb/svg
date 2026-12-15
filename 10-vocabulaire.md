---
layout: page
title: Vocabulaire
permalink: vocabulaire.html
---

## Vocabulaire du SVG

Un peu comme le HTML, le format SVG comporte toute une série de "balises". Il en existe plusieurs dizaines ([voir la liste](https://developer.mozilla.org/fr/docs/Web/SVG/Element)).

### Coordonnées et `viewBox`

Le dessin utilise un système de coordonnées : par défaut, `x` augmente vers la droite et `y` vers le bas. Avec un `viewBox` qui commence par `0 0`, l'origine `(0, 0)` se trouve en haut à gauche de la zone de dessin.

L'attribut `viewBox` définit la zone de dessin visible, sous la forme `min-x min-y largeur hauteur`. Par exemple :

```html
<svg width="200" height="100" viewBox="0 0 100 50">
  <circle cx="50" cy="25" r="20" />
</svg>
```

Ici, la zone de dessin va de 0 à 100 horizontalement et de 0 à 50 verticalement. Le cercle est placé en son centre. `width` et `height` définissent la taille d'affichage : le dessin est affiché à 200 × 100 pixels, soit deux fois la taille de son système de coordonnées.

On peut changer la taille d'affichage sans modifier les coordonnées des formes. Si les proportions de la zone d'affichage et du `viewBox` diffèrent, le dessin conserve par défaut ses proportions et laisse de l'espace sur les côtés ou en haut et en bas.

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

Exemple :

```html
<svg width="100" height="100" viewBox="0 0 100 100" fill="none" stroke="blue" stroke-width="4">
  <rect x="10" y="10" width="80" height="50"/>
</svg>
```

Les attributs `fill`, `stroke` et `stroke-width` définissent ici le remplissage et le contour du rectangle.

Résultat:

<svg width="100" height="100" viewBox="0 0 100 100" fill="none" stroke="blue" stroke-width="4">
  <rect x="10" y="10" width="80" height="50"/>
</svg>

**Les cercles** : on utilise la balise `<circle>` qui a trois attributs: 

- `cx` et `cy` donne la position du centre du cercle.
- `r` est le rayon.

Exemple :

```html
<svg width="100" height="100" viewBox="0 0 100 100" fill="none" stroke="blue" stroke-width="10">
  <circle cx="50" cy="50" r="40"/>
</svg>
```

Résultat:

<svg width="100" height="100" viewBox="0 0 100 100" fill="none" stroke="blue" stroke-width="10">
  <circle cx="50" cy="50" r="40"/>
</svg>

### Exercice : dessiner une maison

Dans une page HTML, crée un SVG de 200 × 200 pixels avec un `viewBox` de `0 0 100 100` :

1. Dessine le corps de la maison avec un rectangle placé en `(20, 40)`, de 60 unités de large et 40 de haut.
2. Dessine une porte avec un rectangle placé en `(40, 55)`, de 20 unités de large et 25 de haut.
3. Dessine une fenêtre ronde de centre `(70, 50)` et de rayon 5.
4. Donne une couleur de remplissage et un contour aux formes, puis change la taille d'affichage à 300 × 300 pixels sans modifier leurs coordonnées.

**À vérifier :** la porte touche le bas du corps de la maison, la fenêtre reste à l'intérieur et le dessin s'agrandit sans changer de proportions.
