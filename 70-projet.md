---
layout: page
title: Projet final
permalink: projet.html
---

## Créer une illustration pour le Web

Réalise une petite illustration ou un pictogramme de ton choix : par exemple une maison, une plante ou un paysage. L'objectif est de réutiliser les techniques du cours dans une page HTML.

### Étapes

1. Dessine ton idée avec plusieurs formes SVG ou crée-la dans un éditeur, puis exporte-la en SVG.
2. Organise au moins deux formes dans un groupe `<g>` et utilise un dégradé. Tu peux aussi ajouter un masque.
3. Intègre le SVG directement dans une page HTML. Utilise un `viewBox` et du CSS pour que l'illustration s'adapte à l'espace disponible sans être déformée.
4. Ajoute une animation CSS courte à une forme. Prévois une version immobile lorsque la réduction des mouvements est demandée ; le dessin doit rester compréhensible sans animation.
5. Si l'illustration apporte une information, donne-lui un nom accessible adapté. Si elle est purement décorative, masque-la aux technologies d'assistance. Vérifie aussi les contrastes utiles.
6. Garde une copie originale, puis vérifie et optimise la version publiée sans supprimer ce qui est nécessaire à son affichage ou à son accessibilité.

Tu peux t'aider des pages [Approfondissement](approfondissement.html), [SVG sur le Web](integration.html) et [Bonnes pratiques](bonnes-pratiques.html).

### À rendre

- La page HTML et, si nécessaire, sa feuille CSS et ses autres fichiers.
- Le fichier SVG original si tu as utilisé un éditeur.
- Une courte explication de ton choix d'accessibilité et des vérifications effectuées.

### Critères de réussite

- L'illustration contient plusieurs formes, un groupe et un dégradé correctement référencé.
- Elle s'affiche sans déformation à deux tailles différentes et ne déborde pas de son conteneur.
- L'animation fonctionne puis s'arrête ; le dessin reste visible et immobile lorsque la réduction des mouvements est activée.
- L'alternative ou le caractère décoratif correspond au rôle réel de l'image ; les informations utiles restent compréhensibles sans la couleur seule.
- Le SVG ne présente pas de perte visible après optimisation ; les références et les éléments utiles sont conservés.
