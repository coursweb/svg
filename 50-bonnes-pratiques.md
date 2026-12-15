---
layout: page
title: Bonnes pratiques
permalink: bonnes-pratiques.html
---

## Rendre les SVG accessibles

L'alternative dépend du rôle de l'image dans son contexte : elle doit transmettre l'information utile, pas nécessairement décrire chaque forme.

### Image porteuse d'information

Avec `<img>`, utilise l'attribut `alt` :

```html
<img src="img/etoile.svg" alt="Évaluation : 5 sur 5">
```

Cette alternative convient si l'étoile représente effectivement cette évaluation. Pour un graphique complexe, donne aussi ses données ou une description détaillée dans le texte de la page.

Pour un SVG directement dans le HTML, on peut associer un titre et, si nécessaire, une description :

```html
<svg viewBox="0 0 100 100" width="100" height="100"
     role="img" aria-labelledby="titre-evaluation" aria-describedby="description-evaluation">
  <title id="titre-evaluation">Évaluation : 5 sur 5</title>
  <desc id="description-evaluation">Une étoile bleue indique la note maximale.</desc>
  <polygon points="50,5 61,35 93,35 67,55 77,87 50,68 23,87 33,55 7,35 39,35" fill="royalblue"/>
</svg>
```

`role="img"` présente l'ensemble comme une image ; `aria-labelledby` et `aria-describedby` le relient au titre et à la description. Les identifiants doivent être uniques dans la page, y compris si plusieurs copies du SVG sont utilisées. Une description supplémentaire n'est pas nécessaire si le titre et le contexte suffisent.

### Image décorative et icône de bouton

Si une image ne fait que répéter un texte voisin ou décorer la page, masque-la aux technologies d'assistance :

```html
<img src="img/etoile.svg" alt="">
```

Pour un SVG inline décoratif, utilise `aria-hidden="true"` sur `<svg>`, comme dans l'exemple « Favoris » de la page [SVG sur le Web](integration.html).

Un bouton qui ne contient qu'une icône doit toutefois avoir un nom accessible. C'est le bouton qui reçoit ce nom, et l'icône reste décorative :

```html
<button type="button" aria-label="Ajouter aux favoris">
  <svg viewBox="0 0 100 100" width="24" height="24" aria-hidden="true">
    <polygon points="50,5 61,35 93,35 67,55 77,87 50,68 23,87 33,55 7,35 39,35"/>
  </svg>
</button>
```

Le nom doit décrire l'action réelle du bouton et être mis à jour si cette action change.

### Contraste et compréhension

Ne transmets pas une information uniquement par la couleur : ajoute par exemple une étiquette ou une forme distinctive. Vérifie le contraste avec les couleurs adjacentes : les éléments graphiques nécessaires à la compréhension visent généralement un rapport d'au moins **3:1** ; pour du texte de taille normale, le minimum est généralement **4,5:1**. Certains cas font l'objet d'exceptions : consulte les critères WCAG et teste aussi le résultat dans son contexte.

## Optimiser sans casser le dessin

Un fichier exporté peut contenir des métadonnées, des groupes ou des décimales inutiles. Réduire son poids facilite son chargement, mais une optimisation trop agressive peut modifier le dessin ou son comportement.

1. Conserve une copie originale modifiable.
2. Compare le poids du fichier avant et après optimisation.
3. Vérifie le rendu à plusieurs tailles, les couleurs et les proportions.
4. Conserve notamment le `viewBox`, les titres et descriptions utiles, ainsi que les identifiants référencés par des dégradés, des masques, du CSS ou des liens.

[SVGO](https://github.com/svg/svgo) est un outil d'optimisation ; [SVGOMG](https://github.com/jakearchibald/svgomg) propose une interface graphique. Examine les options plutôt que de supprimer systématiquement tous les attributs ou métadonnées : certains sont nécessaires à l'affichage ou à l'accessibilité. Ne transmets pas de fichiers confidentiels à un service en ligne sans autorisation.

## Attention aux fichiers de source inconnue

Un SVG est un document qui peut contenir des scripts, des liens et d'autres contenus actifs. Les risques dépendent notamment du contexte d'intégration : un fichier intégré avec `<object>` ou inséré directement dans le HTML ne doit pas être considéré comme une simple image inoffensive.

N'insère pas directement dans une page un SVG non fiable. Pour accepter des fichiers d'autres personnes, utilise une solution de nettoyage adaptée aux SVG avec une liste restrictive d'éléments et d'attributs autorisés, et fais vérifier la stratégie de publication. Les outils d'optimisation ne remplacent pas une validation de sécurité. En cas de doute, demande conseil avant de publier le fichier.

## Exercice : exporter et vérifier une icône

1. Dans Inkscape, dessine une icône simple avec au moins deux formes. Enregistre une version originale modifiable.
2. Enregistre une copie au format **SVG optimisé** avec « Enregistrer sous ». Si tu utilises un autre éditeur, exporte une copie SVG, puis optimise cette copie avec un outil adapté.
3. Compare les tailles des deux fichiers. Ouvre la copie dans un navigateur et compare son aspect à l'original à deux tailles différentes.
4. Intègre la copie avec `<img>` dans une page HTML. Donne-lui une alternative qui correspond à son rôle dans la page.
5. Inspecte le code de la copie : retrouve le `viewBox` et vérifie que les éléments ou identifiants nécessaires n'ont pas disparu.

**À vérifier :** la copie conserve son apparence et ses proportions ; son alternative est pertinente ; son poids a été comparé à celui de l'original. L'optimisation ne garantit pas toujours une réduction pour un fichier déjà simple.

## Pour aller plus loin

- [Images et alternatives textuelles — W3C WAI](https://www.w3.org/WAI/tutorials/images/)
- [Contraste des éléments non textuels — WCAG](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
- [Contraste du texte — WCAG](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
