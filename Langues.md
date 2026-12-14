# Langues

**Français** · [English](Languages)

Le portfolio existe en **français**, à la racine du site, et en **anglais**, sous [`/en/`](https://john7440.github.io/portfolio-showcase/en/). Les deux pages sont générées à la compilation à partir du même gabarit : chacune est complète dans le HTML, lisible sans JavaScript et indexée dans sa langue.

## Le choix automatique

À la première visite, un petit script en tête de la page française regarde la langue préférée du navigateur. Si ce n’est pas le français, il envoie vers la version anglaise, en gardant le lien d’un projet (`#distopia`…). Toutes les autres langues reçoivent donc l’anglais.

Les robots d’indexation ne sont pas redirigés. Des liens `hreflang` (`fr`, `en` et `x-default`) relient les deux versions pour les moteurs de recherche.

## Le sélecteur FR / EN

Un bouton **FR / EN** dans l’en-tête passe d’une version à l’autre. Le choix est retenu dans le navigateur et l’emporte ensuite sur la langue du navigateur, sur les deux pages.

## Ce qui est traduit

- toute l’interface : en-tête, accueil, fenêtre d’embarquement, cartes de gare, panneau des escales, messages et libellés pour les lecteurs d’écran ;
- les quatre fiches projet, y compris les descriptions des captures.

Les noms des projets, les panneaux dessinés dans la scène 3D et les captures des applications restent en français. En anglais, les fiches précisent quand une application est en français.
