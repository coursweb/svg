---
layout: page
title: SVG sur le Web
permalink: integration.html
---

## Choisir une méthode d'intégration

Un SVG peut être utilisé comme un fichier image ou placé directement dans le HTML. Le choix dépend notamment de son rôle et de la manière dont on veut le mettre en forme.

| Méthode | Usage courant | Mise en forme depuis la page |
| --- | --- | --- |
| `<img>` | Image autonome avec une alternative textuelle | Taille de l'image, mais pas les formes internes |
| SVG inline | Icône ou dessin dont on souhaite modifier les formes | Taille, couleurs et formes internes en CSS |
| `background-image` | Image décorative | Taille et position de l'arrière-plan, mais pas les formes internes |
| `<object>` | Document SVG embarqué, éventuellement interactif | Taille de l'objet ; le SVG reste un document séparé |

## Intégrer un fichier avec `<img>`

Télécharge [cet exemple d'étoile](img/etoile.svg) et place-le dans un dossier `img`, à côté de ta page HTML. Tu peux ensuite l'utiliser comme une autre image :

```html
<img class="illustration" src="img/etoile.svg" alt="Étoile bleue">
```

```css
.illustration {
  width: 12rem;
  max-width: 100%;
  height: auto;
}
```

Résultat :

<img src="img/etoile.svg" alt="Étoile bleue" style="width: 12rem; max-width: 100%; height: auto;">

Le chemin `src` est relatif à la page HTML. La largeur est limitée à l'espace disponible et `height: auto` conserve les proportions de l'image. Le `viewBox` du fichier SVG définit son espace de dessin et permet son redimensionnement.

L'attribut `alt` décrit l'image lorsqu'elle apporte une information. Pour une image purement décorative, utilise `alt=""`. Le CSS de la page peut redimensionner `<img>`, mais il ne peut pas cibler le `<polygon>` contenu dans le fichier SVG.

## Placer le SVG directement dans le HTML

Un SVG **inline** fait partie du document HTML. Les sélecteurs CSS de la page peuvent donc cibler ses formes. Dans cet exemple, l'étoile reprend la couleur du texte grâce à `currentColor` :

```html
<span class="favoris">
  <svg class="icone-favoris" viewBox="0 0 100 100" aria-hidden="true">
    <polygon points="50,5 61,35 93,35 67,55 77,87 50,68 23,87 33,55 7,35 39,35"/>
  </svg>
  Favoris
</span>
```

```css
.favoris {
  color: rebeccapurple;
}

.icone-favoris {
  width: 1.5em;
  height: 1.5em;
  vertical-align: middle;
}

.icone-favoris polygon {
  fill: currentColor;
}
```

Résultat :

<span style="color: rebeccapurple;">
  <svg viewBox="0 0 100 100" aria-hidden="true" style="width: 1.5em; height: 1.5em; vertical-align: middle;">
    <polygon points="50,5 61,35 93,35 67,55 77,87 50,68 23,87 33,55 7,35 39,35" fill="currentColor"/>
  </svg>
  Favoris
</span>

Ici, l'icône est décorative : le texte « Favoris » porte déjà l'information, et `aria-hidden="true"` masque le SVG aux technologies d'assistance. Si le dessin apporte une information qui n'est pas donnée par le texte, il lui faut une alternative accessible.

## Utiliser un SVG en arrière-plan CSS

Un arrière-plan convient à une image décorative. Le texte reste dans le HTML, tandis que le SVG est chargé depuis un fichier :

```html
<span class="repere-favoris">Favoris</span>
```

```css
.repere-favoris {
  display: inline-block;
  padding-left: 2em;
  background-image: url("img/etoile.svg");
  background-repeat: no-repeat;
  background-position: left center;
  background-size: 1.5em 1.5em;
}
```

Résultat :

<span style="display: inline-block; padding-left: 2em; background-image: url('img/etoile.svg'); background-repeat: no-repeat; background-position: left center; background-size: 1.5em 1.5em;">Favoris</span>

Dans une feuille CSS séparée, le chemin de `url(...)` est relatif au fichier CSS, et non à la page HTML. Le CSS de la page ne peut pas cibler les formes internes du fichier utilisé en arrière-plan. Ne transmets pas une information uniquement par une image d'arrière-plan : elle n'a pas d'alternative textuelle propre.

## Et `<object>` ?

`<object>` embarque le SVG comme un document distinct :

```html
<object data="img/etoile.svg" type="image/svg+xml" width="100" height="100">
  Étoile bleue
</object>
```

Son contenu peut servir de solution de repli si le document ne peut pas être chargé. Ce mode peut être utile pour un SVG interactif, mais il est généralement inutile pour une image ou une icône simple. Comme avec `<img>`, les sélecteurs CSS de la page ne ciblent pas directement les formes du document embarqué.

## Exercice : intégrer une icône

Crée une page HTML et un dossier `img` contenant le fichier [etoile.svg](img/etoile.svg).

1. Affiche l'étoile avec `<img>` et donne-lui une alternative textuelle adaptée.
2. Limite sa largeur à `8rem` et conserve ses proportions quand l'espace disponible diminue.
3. Ajoute, à côté du texte « Favoris », une étoile SVG inline décorative avec `fill="currentColor"`.
4. Applique une couleur au texte et vérifie que l'étoile inline la reprend. Change ensuite cette couleur.

**À vérifier :** l'image externe reste proportionnée et ne déborde pas ; l'icône inline change de couleur avec le texte, tandis que l'étoile du fichier externe conserve sa couleur d'origine.

Pour aller plus loin, consulte les [bonnes pratiques](bonnes-pratiques.html) sur l'accessibilité, l'optimisation et la sécurité.
