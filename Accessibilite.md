# Accessibilité

## Mouvements réduits

Le mode **mouvements réduits** suit le réglage `prefers-reduced-motion` du système et peut aussi s’activer avec le bouton ◎. Dans ce mode, le train ne bouge plus au défilement, les trajets vers une gare se font d’un saut et la promenade automatique est désactivée.

## Clavier et lecteurs d’écran

- Un lien d’évitement mène directement aux projets.
- Échap arrête un trajet en cours.
- Les contrôles ont des libellés explicites pour les lecteurs d’écran, qui changent avec leur état.
- Les fiches projet sont des `<dialog>` natifs : le focus y entre à l’ouverture et revient à son point de départ à la fermeture.

## Sans 3D ni JavaScript

- Si WebGL n’est pas disponible, un message remplace la scène. Les projets restent accessibles plus bas dans la page.
- Sans JavaScript, la section du voyage est masquée et les projets restent lisibles avec leurs liens.
