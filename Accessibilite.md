# Accessibilité

**Français** · [English](Accessibility)

## Mouvements réduits

Le mode **mouvements réduits** suit le réglage `prefers-reduced-motion` du système et peut aussi s’activer avec le bouton ◎. Dans ce mode, le train ne bouge plus au défilement, les trajets vers une gare se font d’un saut et la promenade automatique est désactivée : le bouton de la fenêtre d’embarquement devient « Rejoindre la première escale ».

## Clavier et lecteurs d’écran

- Un lien d’évitement mène directement aux projets.
- Échap arrête un trajet en cours.
- Quand la fenêtre d’embarquement se ferme, le focus passe sur le bouton de promenade au lieu de se perdre.
- Les contrôles ont des libellés explicites pour les lecteurs d’écran, qui changent avec leur état.
- Les fiches projet sont des `<dialog>` natifs : le focus y entre à l’ouverture et revient à son point de départ à la fermeture.
- Chaque page déclare sa langue (`lang="fr"` ou `lang="en"`) pour que les lecteurs d’écran prononcent correctement.

## Sans 3D ni JavaScript

- Si WebGL n’est pas disponible, un message remplace la scène. Les projets restent accessibles plus bas dans la page.
- Sans JavaScript, la section du voyage est masquée et les projets restent lisibles avec leurs liens.
