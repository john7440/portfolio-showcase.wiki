# Le son

**Français** · [English](Sound)

Le son est désactivé par défaut. Le bouton du son l’active ou le coupe, et le grand bouton **Partir en voyage** de la fenêtre d’embarquement l’active en même temps que le départ, sauf si le visiteur l’avait coupé lors d’une visite précédente.

## Des bruits synthétisés

Le souffle de la vapeur, le roulement et les chocs des rails ne sont pas des fichiers : ils sont **synthétisés** en PCM au démarrage, à partir d’une graine fixe, puis joués en boucle. Leur vitesse de lecture et leur volume suivent la vitesse réelle du train. Les extrémités des boucles sont adoucies pour éviter les clics.

## L’arrivée en gare

Un sifflet à trois notes, lui aussi synthétisé, annonce chaque arrivée. Il ne sonne qu’une fois par arrivée : le train doit quitter la gare pour pouvoir le redéclencher.

## L’écho de la vallée

Une réverbération stéréo, générée à l’activation du son, simule l’écho de la vallée sur les bruits du train.

## La musique

*Reverie* de Scott Buckley ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) accompagne le voyage. Elle n’est téléchargée qu’à l’activation du son et joue sous les bruits du train. Voir les [crédits](https://github.com/john7440/portfolio-showcase/blob/main/CREDITS.md).

## Un choix retenu

Le site se souvient du choix du visiteur dans son navigateur. S’il avait laissé le son activé, le bouton pulse doucement à son retour et le son reprend à son premier clic, toucher ou touche du clavier : les navigateurs interdisent de démarrer le son sans un geste. Couper le son est retenu de la même façon.

## Discrétion

Tout se coupe quand l’onglet est caché ou que la scène sort de l’écran, et reprend au retour.
