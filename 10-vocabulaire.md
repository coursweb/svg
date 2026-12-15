---
layout: page
title: Vocabulaire
permalink: vocabulaire.html
---

## Vocabulaire du SVG

Un peu comme le HTML, le format SVG comporte toute une série de "balises". Il en existe plusieurs dizaines ([voir la liste](https://developer.mozilla.org/fr/docs/Web/SVG/Reference/Element)).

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
- les polygones et les lignes brisées : `<polygon/>` et `<polyline/>`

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

**Les autres formes** :

- `<ellipse>` utilise `cx` et `cy` pour son centre, `rx` pour son rayon horizontal et `ry` pour son rayon vertical.
- `<line>` relie le point `(x1, y1)` au point `(x2, y2)`. Il faut lui donner un contour pour la voir.
- `<polygon>` relie les points de l'attribut `points` et ferme la forme en revenant au premier point.
- `<polyline>` relie aussi les points de `points`, mais ne trace pas automatiquement de segment entre le dernier et le premier.

Exemple :

```html
<svg width="300" height="100" viewBox="0 0 300 100" fill="none" stroke="blue" stroke-width="3">
  <ellipse cx="45" cy="50" rx="30" ry="20"/>
  <line x1="90" y1="75" x2="140" y2="25"/>
  <polygon points="160,75 185,25 210,75"/>
  <polyline points="230,75 255,25 280,75"/>
</svg>
```

Résultat :

<svg width="300" height="100" viewBox="0 0 300 100" fill="none" stroke="blue" stroke-width="3">
  <ellipse cx="45" cy="50" rx="30" ry="20"/>
  <line x1="90" y1="75" x2="140" y2="25"/>
  <polygon points="160,75 185,25 210,75"/>
  <polyline points="230,75 255,25 280,75"/>
</svg>

### Exercice : dessiner une maison

Dans une page HTML, crée un SVG de 200 × 200 pixels avec un `viewBox` de `0 0 100 100` :

1. Dessine le corps de la maison avec un rectangle placé en `(20, 40)`, de 60 unités de large et 40 de haut.
2. Dessine une porte avec un rectangle placé en `(40, 55)`, de 20 unités de large et 25 de haut.
3. Dessine une fenêtre ronde de centre `(70, 50)` et de rayon 5.
4. Donne une couleur de remplissage et un contour aux formes, puis change la taille d'affichage à 300 × 300 pixels sans modifier leurs coordonnées.

**À vérifier :** la porte touche le bas du corps de la maison, la fenêtre reste à l'intérieur et le dessin s'agrandit sans changer de proportions.

Ajoute ensuite un toit triangulaire avec `<polygon>` : ses trois sommets sont `(15, 40)`, `(50, 15)` et `(85, 40)`. Place-le après le corps de la maison dans le code : les éléments dessinés plus tard apparaissent par-dessus les précédents.

### Les chemins : `<path>`

Un chemin permet de dessiner des formes plus libres. Son attribut `d` contient une suite de commandes et de coordonnées :

- `M x y` déplace le point de départ sans tracer de ligne.
- `L x y` trace une ligne jusqu'au point indiqué.
- `H x` et `V y` tracent respectivement une ligne horizontale et une ligne verticale.
- `Q x1 y1 x y` trace une courbe jusqu'à `(x, y)`, guidée par le point de contrôle `(x1, y1)`.
- `Z` ferme le chemin en traçant un segment vers son point de départ.

Ces commandes en majuscules utilisent des coordonnées absolues. Leurs équivalents en minuscules utilisent des déplacements relatifs au point courant.

Exemple : un chemin fermé pour une enveloppe et un chemin ouvert pour son rabat.

```html
<svg width="160" height="100" viewBox="0 0 160 100" fill="none" stroke="blue" stroke-width="3">
  <path d="M 20 25 H 140 V 75 H 20 Z"/>
  <path d="M 20 25 L 80 60 L 140 25"/>
</svg>
```

Résultat :

<svg width="160" height="100" viewBox="0 0 160 100" fill="none" stroke="blue" stroke-width="3">
  <path d="M 20 25 H 140 V 75 H 20 Z"/>
  <path d="M 20 25 L 80 60 L 140 25"/>
</svg>

Le premier chemin revient à son point de départ grâce à `Z` ; le second reste ouvert. `fill="none"` évite de remplir l'intérieur des formes.

### Exercice : tracer un fanion

Dans un SVG avec `viewBox="0 0 100 100"`, utilise un seul `<path>` pour relier les points `(20, 20)`, `(80, 40)` et `(20, 60)`, puis fermer la forme. Donne-lui un remplissage et un contour.

**À vérifier :** le fanion forme un triangle pointant vers la droite et le contour revient à son point de départ.

Ajoute un second chemin ouvert, sans remplissage, qui part de `(20, 60)` et utilise `Q` avec le point de contrôle `(40, 80)` pour arriver à `(20, 90)`.

**À vérifier :** une courbe visible part du bas du fanion et rejoint le point `(20, 90)`.
