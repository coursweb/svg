# Le format SVG 

SVG est un format d'images vectorielles (le terme signifie : 
*Scalable Vector Graphics*). Les images vectorielles peuvent être redimensionnées sans perte de qualité.

Contrairement à une image matricielle, composée de pixels, une image vectorielle décrit notamment des formes et leurs propriétés. Le SVG convient donc bien aux logos et aux icônes ; les images matricielles sont souvent plus adaptées aux photographies.

SVG est une norme développée par le World Wide Web Consortium (W3C) depuis 1999. Il est explicitement conçu pour fonctionner avec d'autres standards du W3C comme CSS.

## Objectifs

Ce cours propose de découvrir comment :

- distinguer une image vectorielle d'une image matricielle ;
- lire et créer un fichier SVG avec des formes simples ;
- comprendre les coordonnées et le `viewBox` ;
- modifier l'apparence d'un dessin avec CSS ;
- intégrer un SVG accessible dans une page web.

## Parcours

1. [Vocabulaire](vocabulaire.html) : coordonnées, formes et chemins.
2. [Propriétés](proprietes.html) : remplissage, contour, couleurs et transformations.
3. [SVG sur le Web](integration.html) : intégration dans une page et exercice pratique.
4. [Bonnes pratiques](bonnes-pratiques.html) : accessibilité, optimisation et sécurité.
5. [Approfondissement](approfondissement.html) : groupes, dégradés, masques et animations.
6. [Projet final](projet.html) : créer et intégrer une illustration.

Pour poursuivre : [collections d'icônes](icones.html), [éditeurs SVG](editeurs.html) et [ressources](ressources.html).

## Un premier exemple

Exemple de SVG venant de [https://iconsvg.xyz/](https://iconsvg.xyz/) :

```html
<svg width="100" height="100" viewBox="0 0 24 24" fill="none" stroke="#9013fe" stroke-width="2" stroke-linecap="round"
    stroke-linejoin="round">
  <line x1="18" y1="6" x2="6" y2="18" />
  <line x1="6" y1="6" x2="18" y2="18" />
</svg>
```

La balise `<svg>` délimite le dessin. Ici, les deux éléments `<line>` tracent les diagonales d'une croix. L'attribut `viewBox` définit l'espace de coordonnées utilisé pour les placer ; les attributs `width` et `height` définissent la taille d'affichage.

Le résultat: 

<svg width="100" height="100" viewBox="0 0 24 24" fill="none" stroke="#9013fe" stroke-width="2" stroke-linecap="round"
    stroke-linejoin="round">
  <line x1="18" y1="6" x2="6" y2="18" />
  <line x1="6" y1="6" x2="18" y2="18" />
</svg>