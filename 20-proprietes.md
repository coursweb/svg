---
layout: page
title: Propriétés
permalink: proprietes.html
---

## Remplissage et contour

Les éléments SVG peuvent recevoir des attributs de présentation :

- `fill` définit le remplissage ; `fill="none"` le supprime.
- `stroke` définit la couleur du contour ; `stroke="none"` le supprime.
- `stroke-width` définit l'épaisseur du contour.
- `stroke-linecap` définit l'extrémité des lignes, par exemple `round` pour une extrémité arrondie.
- `stroke-linejoin` définit la jonction entre les segments, par exemple `round` pour un angle arrondi.

Par défaut, le remplissage est noir et il n'y a pas de contour. Ces propriétés peuvent être placées sur une forme ou héritées depuis un élément parent, comme `<svg>`.

```html
<svg width="160" height="100" viewBox="0 0 160 100">
  <rect x="15" y="20" width="55" height="60"
        fill="gold" stroke="darkblue" stroke-width="4"/>
  <path d="M 95 75 L 120 25 L 145 75" fill="none"
        stroke="darkblue" stroke-width="6"
        stroke-linecap="round" stroke-linejoin="round"/>
</svg>
```

Résultat :

<svg width="160" height="100" viewBox="0 0 160 100">
  <rect x="15" y="20" width="55" height="60"
        fill="gold" stroke="darkblue" stroke-width="4"/>
  <path d="M 95 75 L 120 25 L 145 75" fill="none"
        stroke="darkblue" stroke-width="6"
        stroke-linecap="round" stroke-linejoin="round"/>
</svg>

### Exercice : modifier l'apparence

Reprends cet exemple. Donne au rectangle un remplissage bleu clair et un contour de 2 unités, puis remplace les extrémités arrondies du chemin par `butt`.

**À vérifier :** le rectangle a changé de couleur et de contour ; les deux extrémités du chemin sont maintenant plates.

## Couleurs avec CSS et `currentColor`

`fill`, `stroke` et `stroke-width` peuvent aussi être définis en CSS. `currentColor` reprend la valeur de la propriété CSS `color` de l'élément.

```html
<svg class="exemple-couleur" width="100" height="100" viewBox="0 0 100 100" style="color: rebeccapurple">
  <style>
    .exemple-couleur circle {
      fill: currentColor;
      stroke: black;
      stroke-width: 3;
    }
  </style>
  <circle cx="50" cy="50" r="35"/>
</svg>
```

Résultat :

<svg class="exemple-couleur" width="100" height="100" viewBox="0 0 100 100" style="color: rebeccapurple">
  <style>
    .exemple-couleur circle {
      fill: currentColor;
      stroke: black;
      stroke-width: 3;
    }
  </style>
  <circle cx="50" cy="50" r="35"/>
</svg>

Ici, le cercle hérite de la couleur du SVG et la règle CSS l'utilise comme remplissage. Une règle CSS peut prendre le pas sur un attribut de présentation comme `fill`.

### Exercice : utiliser `currentColor`

Dans l'exemple ci-dessus, remplace `rebeccapurple` par `tomato`, puis utilise `currentColor` pour le contour dans la règle CSS à la place de `black`.

**À vérifier :** le remplissage et le contour prennent tous deux la nouvelle couleur.

## Transformations

L'attribut `transform` permet de modifier la position ou la forme d'un élément :

- `translate(x y)` le déplace de `x` unités horizontalement et de `y` verticalement.
- `rotate(angle cx cy)` le fait tourner d'un angle en degrés autour du point `(cx, cy)`. Sans centre indiqué, la rotation se fait autour de `(0, 0)`.
- `scale(s)` l'agrandit ou le réduit selon le facteur `s`, par rapport à l'origine.

Dans cet exemple, le rectangle gris montre la position de départ et le rectangle bleu est tourné autour de son centre, puis déplacé :

```html
<svg width="240" height="160" viewBox="0 0 120 80">
  <rect x="15" y="15" width="30" height="16" fill="lightgray"/>
  <rect x="15" y="15" width="30" height="16" fill="royalblue"
        transform="translate(50 20) rotate(30 30 23)"/>
</svg>
```

Résultat :

<svg width="240" height="160" viewBox="0 0 120 80">
  <rect x="15" y="15" width="30" height="16" fill="lightgray"/>
  <rect x="15" y="15" width="30" height="16" fill="royalblue"
        transform="translate(50 20) rotate(30 30 23)"/>
</svg>

Les coordonnées du centre de rotation sont celles du rectangle avant son déplacement. L'ordre des transformations est important : l'inverser peut produire un résultat différent.

### Exercice : déplacer et tourner

Reprends cet exemple et remplace l'angle de rotation par `90`. Supprime ensuite `translate(50 20)` pour observer le rectangle bleu sans déplacement.

**À vérifier :** le rectangle bleu est vertical et tourne autour de son centre ; sans translation, son centre coïncide avec celui du rectangle gris.

Essaie enfin `transform="scale(2)"` à la place des deux transformations. **À vérifier :** les dimensions et la distance à l'origine du rectangle bleu sont doublées.
