# Performances

**Français** · [English](Performance)

Une scène 3D complète doit rester fluide sur un ordinateur comme sur une tablette. Le site adapte son rendu à l’appareil et évite tout travail inutile.

## Un réglage par appareil

| | Ordinateur | Ordinateur léger | Téléphone | Tablette |
|---|---|---|---|---|
| Images par seconde | 60 au plus | 30 | 30 | 30 |
| Densité de pixels | jusqu’à 1,35 | 1 au plus | 1,25, budget de 780 000 pixels | 1,25, budget de 780 000 pixels |
| Carte d’ombres | 2048 px | 1024 px | 1024 px | 1024 px |
| Lumières chaudes / lampadaires | 8 / 4 | 4 / 2 | 4 / 2 | 4 / 2 |
| Mise à jour des ombres en mouvement | toutes les 32 ms | toutes les 66 ms | toutes les 66 ms | toutes les 150 ms |
| Ombres des sapins | oui | petits ronds flous | oui | oui |
| Ombre du phare | oui | non | oui | oui |
| Intensité des ombres | 100 % | 60 % | 100 % | 100 % |
| Reflet du lac | oui | non | oui | non |

Un appareil tactile est traité comme un téléphone ou une tablette, quelle que soit la largeur de son écran. Une tablette se reconnaît à son plus petit côté, d’au moins 600 px. Elle a plusieurs fois les pixels d’un téléphone : les images qui recalculent les ombres ou le reflet du lac lui coûtaient deux à trois fois une image normale et se voyaient comme des saccades.

## Le mode léger des ordinateurs modestes

Un ordinateur sans écran tactile n’est pas forcément puissant. Un PC modeste passe en **mode léger** de trois façons :

- **Dès le départ**, si sa carte graphique est ancienne ou logicielle (Intel HD/UHD, SwiftShader, llvmpipe…), s’il a 4 Go de mémoire ou moins, ou 2 cœurs de processeur au plus.
- **En cours de route**, si le moniteur de performances constate qu’il ne tient pas 60 images par seconde. Il passe alors en direct à 30 images par seconde, avec moins de pixels, des ombres rafraîchies moins souvent et des sapins sans ombre portée. Les mesures prises quand la fenêtre n’a pas le focus, ou juste après une pause du rendu, sont ignorées : un onglet en arrière-plan ne fait pas passer un bon PC en mode léger.
- **À la visite suivante**, puisque le choix est retenu dans le navigateur. Le site démarre alors aussi avec la carte d’ombres réduite, moins de lumières, sans ombre du phare et sans miroir du lac. Ces réglages ne changent qu’au démarrage : les modifier en pleine visite recompilerait les shaders, un à-coup pire que celui qu’on veut éviter.

Les sapins sont l’essentiel du calcul des ombres, puisque chacun est dessiné une seconde fois dans la carte d’ombres. En mode léger, **un petit rond flou** au pied de chaque arbre remplace son ombre, en un seul appel de dessin pour toute la forêt. Les autres ombres sont adoucies pour s’accorder avec ces ronds.

Pour tester : `?qualite=leger` force le mode léger, `?qualite=complet` revient à la qualité complète et efface le choix retenu, et `?perf` affiche en bas à gauche le mode, les images par seconde, la plus longue image, les à-coups et la carte graphique.

## Une cadence régulière plutôt que maximale

- **Sur téléphone et tablette**, le rendu est plafonné à **30 images par seconde**. Une cadence stable paraît plus fluide qu’une cadence qui oscille entre 25 et 60, et elle laisse la marge pour une image plus nette.
- **Sur ordinateur**, il est plafonné à **60 images par seconde**. Un écran à 120 Hz ne double plus le travail du GPU pour un train qui avance lentement.
- La boucle de plafonnement compense les arrondis : elle tient 30 images par seconde sur des écrans à 60, 90 ou 120 Hz.

Mesuré sur téléphone et tablette : 30 images par seconde régulières, des images de 31 à 36 ms.

## Ne dessiner que ce qui compte

- La boucle de rendu **s’arrête** quand l’onglet est caché ou que la section du voyage sort de l’écran.
- **Les ombres** et **le reflet du lac** ne sont pas recalculés à chaque image : leur fréquence dépend du mouvement du train et de l’appareil. Un train à l’arrêt réutilise la même ombre. Ils ne tombent jamais sur la même image : le reflet attend l’image suivante, ce qui évite une image trois fois plus lourde que les autres.
- **Les objets semblables** sont fusionnés en une seule géométrie ou instanciés : voussoirs, arbres, maisons, objets d’hiver.
- **Les lumières chaudes** sont limitées à un budget fixe, attribué aux sources proches du train.
- **La forêt** est découpée en tronçons de 90 m : ceux hors du champ de la caméra et de la carte d’ombres ne sont pas dessinés.
- **Au-delà du brouillard**, rien n’est dessiné : quand l’arrivée au Refuge regarde toute la vallée, les gares, le viaduc et le village lointains ne coûtent rien. Les appels de dessin y passent de 521 à 168.

## Un filet de sécurité

Si le rendu reste trop lent malgré ces réglages, un moniteur de performances (drei) fait passer un ordinateur en mode léger, puis baisse encore la résolution du canvas. Il ne s’active qu’une fois la scène prête : la compilation du premier affichage ne le déclenche pas par erreur.

## Le chargement

- **Une affiche** remplace la scène pendant le chargement, avec une version par format d’écran, et la **fenêtre d’embarquement** annonce le départ dès le premier affichage. Elle n’a pas d’animation d’entrée : la construction de la scène occupe le navigateur et figerait l’apparition à mi-chemin.
- **La scène 3D** est chargée en différé, après l’affichage de la page.
- **Les captures** des projets sont en WebP et ne se chargent qu’au moment de les voir.
- **La police** est servie par le site et préchargée.
- **La musique** (3,6 Mo, MP3 128 kbit/s) n’est téléchargée qu’à l’activation du son.
- **Pas de flou d’arrière-plan** (`backdrop-filter`) : les panneaux ont des fonds opaques, beaucoup moins coûteux à afficher par-dessus une scène 3D animée.
- **Les programmes WebGL** sont compilés avant le premier trajet, pour éviter les saccades à la première apparition d’un objet.
