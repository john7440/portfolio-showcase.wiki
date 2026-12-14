# Technologies

**Français** · [English](Tech-stack)

| Rôle | Technologie | Utilisation |
|---|---|---|
| Site | [Astro 6](https://astro.build) | Génère deux pages HTML statiques à partir d’un même gabarit : le français à la racine, l’anglais sous `/en/`. Le contenu des projets est déjà dans le HTML : il reste lisible sans JavaScript et par les moteurs de recherche |
| Interface | [React 19](https://react.dev) | Une seule île interactive, chargée dès l’ouverture : le voyage, la fenêtre d’embarquement, la carte de gare, les contrôles et les fiches projet |
| 3D | [three.js](https://threejs.org) r180 | Rendu WebGL du paysage, du train, des gares, de l’eau et de la lumière |
| 3D déclarative | [React Three Fiber 9](https://r3f.docs.pmnd.rs) et [drei 10](https://github.com/pmndrs/drei) | La scène est écrite en composants React. drei fournit le moniteur de performances qui ajuste la résolution |
| Animation | [GSAP 3](https://gsap.com) et ScrollTrigger | Relie le défilement à la position du train et anime les trajets |
| Son | Web Audio API | Bruits du train synthétisés, réverbération de vallée, musique |
| Langage | TypeScript 5.9 | Tout le code de l’application, vérifié par `astro check` |
| Tests | `node:test` | 47 tests unitaires de la logique sans rendu, exécutés en quelques secondes : relief et voie, son, lumières chaudes, plan de vitesse, forêt, préparation de la scène |
| Police | DM Sans ([Fontsource](https://fontsource.org)), Georgia | Servie par le site lui-même, sans appel à un service externe |
| Images | WebP | Affiches d’ouverture et captures des projets |

## Ce qui n’est pas téléchargé

Aucun modèle 3D ni texture de décor n’est téléchargé : le terrain, les arbres, le viaduc, le train et les gares sont construits en code au chargement. Les seuls fichiers externes à la page sont le panorama du ciel, la musique (seulement si le son est activé) et les images de l’interface.

## Publication

Le site est compilé par Astro en fichiers statiques (`index.html` et `en/index.html`), publiés tels quels par GitHub Pages depuis la branche `main` de ce dépôt. Tous les chemins de fichiers passent par une fonction qui ajoute le préfixe du site, ce qui lui permet de fonctionner sous `/portfolio-showcase/`.
