# Au fil des projets — sous le capot

**Français** · [English](English)

Ce wiki explique comment fonctionne le portfolio **[Au fil des projets](https://john7440.github.io/portfolio-showcase/)** : un train à vapeur traverse de nuit une vallée alpine enneigée en 3D et s’arrête à une gare pour chacun des quatre projets, Distopia, Tartiflette Express, Carnet de rando et Refuge LMS. Le site existe en français et en [anglais](https://john7440.github.io/portfolio-showcase/en/).

## Sous la vapeur · Les coulisses du voyage

Six infographies de 20 secondes pour comprendre comment la forêt, la locomotive et la neige prennent vie

[![Aperçu des six épisodes](https://raw.githubusercontent.com/john7440/portfolio-showcase/main/docs/09-Infographies/apercu.jpg)](https://john7440.github.io/portfolio-showcase/docs/09-Infographies/la-foret-joue-collectif.html)

[**Lancer le premier épisode**](https://john7440.github.io/portfolio-showcase/docs/09-Infographies/la-foret-joue-collectif.html) · [Les six épisodes](Sous-la-vapeur)

## Les pages

- **[[Technologies]]** : les outils utilisés et leur rôle
- **[[Le voyage|Le-voyage]]** : le chargement et la fenêtre d’embarquement, du défilement de la page à la position du train, la promenade automatique, la caméra et la carte de gare
- **[[La scène 3D|La-scene-3D]]** : un paysage entièrement généré en code
- **[[Performances]]** : comment le site reste fluide sur ordinateur, téléphone et tablette
- **[[Le son|Le-son]]** : des bruits de train synthétisés dans le navigateur
- **[[Accessibilité|Accessibilite]]** : mouvements réduits, clavier, lecteurs d’écran et version sans JavaScript
- **[[Langues]]** : la version anglaise, choisie selon la langue du navigateur

## En une phrase

Une page **Astro** statique porte une île **React** qui relie le défilement à la position du train avec **GSAP**, pendant que **three.js** dessine la vallée, le train et les gares, tous construits en code au chargement.
