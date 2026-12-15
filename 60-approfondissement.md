---
layout: page
title: Approfondissement
permalink: approfondissement.html
---

## Regrouper des formes avec `<g>`

L'élément `<g>` regroupe plusieurs formes. Il permet notamment de leur appliquer une transformation ou des propriétés communes :

```html
<svg width="200" height="100" viewBox="0 0 200 100" aria-hidden="true">
  <g fill="royalblue" transform="translate(40 10)">
    <rect x="0" y="30" width="60" height="50"/>
    <polygon points="-5,30 30,0 65,30"/>
  </g>
</svg>
```

Résultat :

<svg width="200" height="100" viewBox="0 0 200 100" aria-hidden="true">
  <g fill="royalblue" transform="translate(40 10)">
    <rect x="0" y="30" width="60" height="50"/>
    <polygon points="-5,30 30,0 65,30"/>
  </g>
</svg>

Le rectangle et le toit héritent du remplissage bleu et sont déplacés ensemble. Une forme peut définir son propre `fill` pour remplacer celui du groupe.

**À essayer :** remplace `translate(40 10)` par `translate(100 10)` : les deux formes se déplacent ensemble.

## Créer un dégradé

`<defs>` contient des éléments définis pour être réutilisés ; ils ne sont pas dessinés directement. Un `<linearGradient>` est identifié par un `id`, puis utilisé avec `fill="url(#...)"` :

```html
<svg width="200" height="100" viewBox="0 0 200 100" aria-hidden="true">
  <defs>
    <linearGradient id="degrade-cours" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="navy"/>
      <stop offset="100%" stop-color="deepskyblue"/>
    </linearGradient>
  </defs>
  <rect x="10" y="10" width="180" height="80" fill="url(#degrade-cours)"/>
</svg>
```

Résultat :

<svg width="200" height="100" viewBox="0 0 200 100" aria-hidden="true">
  <defs>
    <linearGradient id="degrade-cours" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="navy"/>
      <stop offset="100%" stop-color="deepskyblue"/>
    </linearGradient>
  </defs>
  <rect x="10" y="10" width="180" height="80" fill="url(#degrade-cours)"/>
</svg>

Les éléments `<stop>` définissent les couleurs et leur position entre le début et la fin du dégradé. Ici, il va de gauche à droite. Les identifiants doivent être uniques dans la page : change l'`id` **et** sa référence si tu copies cet exemple plusieurs fois.

**À essayer :** ajoute un troisième `<stop>` à `offset="50%"`, puis change sa couleur. Le dégradé passe désormais par cette couleur au milieu.

## Masquer une partie d'un dessin

Un `<mask>` contrôle la visibilité d'un élément. Dans cet exemple, le masque utilise la luminosité : le blanc laisse voir le dessin et le noir le masque. Les gris permettent des niveaux de transparence intermédiaires.

```html
<svg width="200" height="100" viewBox="0 0 200 100" aria-hidden="true">
  <defs>
    <mask id="masque-cours" maskUnits="userSpaceOnUse" x="0" y="0" width="200" height="100">
      <rect x="0" y="0" width="200" height="100" fill="white"/>
      <circle cx="100" cy="50" r="25" fill="black"/>
    </mask>
  </defs>
  <rect x="10" y="10" width="180" height="80" fill="royalblue" mask="url(#masque-cours)"/>
</svg>
```

Résultat :

<svg width="200" height="100" viewBox="0 0 200 100" aria-hidden="true">
  <defs>
    <mask id="masque-cours" maskUnits="userSpaceOnUse" x="0" y="0" width="200" height="100">
      <rect x="0" y="0" width="200" height="100" fill="white"/>
      <circle cx="100" cy="50" r="25" fill="black"/>
    </mask>
  </defs>
  <rect x="10" y="10" width="180" height="80" fill="royalblue" mask="url(#masque-cours)"/>
</svg>

Le rectangle blanc rend la zone visible ; le cercle noir y crée un trou. Là aussi, chaque copie du masque doit avoir un identifiant unique et une référence correspondante.

**À essayer :** remplace `black` par `gray` : le cercle laisse voir une partie du bleu.

## Animer avec CSS

Les formes SVG inline peuvent être animées avec CSS. Ici, l'opacité du cercle varie deux fois, puis l'animation s'arrête :

```html
<svg width="100" height="100" viewBox="0 0 100 100" aria-hidden="true">
  <style>
    @keyframes cours-pulsation {
      50% { opacity: 0.3; }
    }

    @media (prefers-reduced-motion: no-preference) {
      .cours-lueur {
        animation: cours-pulsation 2s ease-in-out 2;
      }
    }
  </style>
  <circle class="cours-lueur" cx="50" cy="50" r="35" fill="royalblue"/>
</svg>
```

Résultat :

<svg width="100" height="100" viewBox="0 0 100 100" aria-hidden="true">
  <style>
    @keyframes cours-pulsation {
      50% { opacity: 0.3; }
    }

    @media (prefers-reduced-motion: no-preference) {
      .cours-lueur {
        animation: cours-pulsation 2s ease-in-out 2;
      }
    }
  </style>
  <circle class="cours-lueur" cx="50" cy="50" r="35" fill="royalblue"/>
</svg>

La règle `@media` n'active l'animation que si la personne n'a pas demandé une réduction des mouvements dans les réglages de son appareil. Sans animation, le cercle reste visible. Une information importante ne doit pas dépendre du mouvement.

**À essayer :** modifie la durée à `1s`, puis active la réduction des animations dans les réglages de ton appareil et recharge la page. Le cercle doit rester immobile.

Tu peux maintenant réunir ces notions dans le [projet final](projet.html).
