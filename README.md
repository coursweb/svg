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

On commence par observer la structure d'un SVG, puis on apprend à placer des formes dans son espace de dessin. On découvre ensuite leurs propriétés visuelles, avant de choisir des outils et des ressources pour créer ses propres illustrations et icônes.

La page [SVG sur le Web](integration.html) présente les méthodes d'intégration et propose un exercice pratique.
La page [Bonnes pratiques](bonnes-pratiques.html) aborde l'accessibilité, l'optimisation et la sécurité.
Les pages [Approfondissement](approfondissement.html) et [Projet final](projet.html) permettent ensuite de mettre ces notions en pratique.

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