# Performances

Une scène 3D complète doit rester fluide sur un ordinateur comme sur une tablette. Le site adapte son rendu à l’appareil et évite tout travail inutile.

## Un réglage par appareil

| | Ordinateur | Téléphone | Tablette |
|---|---|---|---|
| Images par seconde | 60 au plus | 30 | 30 |
| Densité de pixels | jusqu’à 1,35 | 1,25, budget de 780 000 pixels | 1,25, budget de 780 000 pixels |
| Carte d’ombres | 2048 px | 1024 px | 1024 px |
| Arbres détaillés jusqu’à | 48 m | 22 m | 22 m |
| Lumières chaudes / lampadaires | 8 / 4 | 4 / 2 | 4 / 2 |
| Mise à jour des ombres en mouvement | toutes les 32 ms | toutes les 66 ms | toutes les 150 ms |
| Reflet du lac | oui | oui | non |

Un appareil tactile est traité comme un téléphone ou une tablette, quelle que soit la largeur de son écran. Une tablette se reconnaît à son plus petit côté, d’au moins 600 px. Elle a plusieurs fois les pixels d’un téléphone : les images qui recalculent les ombres ou le reflet du lac lui coûtaient deux à trois fois une image normale et se voyaient comme des saccades.

## Une cadence régulière plutôt que maximale

- **Sur téléphone et tablette**, le rendu est plafonné à **30 images par seconde**. Une cadence stable paraît plus fluide qu’une cadence qui oscille entre 25 et 60, et elle laisse la marge pour une image plus nette.
- **Sur ordinateur**, il est plafonné à **60 images par seconde**. Un écran à 120 Hz ne double plus le travail du GPU pour un train qui avance lentement.
- La boucle de plafonnement compense les arrondis : elle tient 30 images par seconde sur des écrans à 60, 90 ou 120 Hz.

Mesuré sur téléphone et tablette : 30 images par seconde régulières, des images de 31 à 36 ms.

## Ne dessiner que ce qui compte

- La boucle de rendu **s’arrête** quand l’onglet est caché ou que la section du voyage sort de l’écran.
- **Les ombres** et **le reflet du lac** ne sont pas recalculés à chaque image : leur fréquence dépend du mouvement du train et de l’appareil. Un train à l’arrêt réutilise la même ombre.
- **Les objets semblables** sont fusionnés en une seule géométrie ou instanciés : voussoirs, arbres, maisons, objets d’hiver.
- **Les lumières chaudes** sont limitées à un budget fixe, attribué aux sources proches du train.
- **Les arbres lointains** sont des cartes plates au lieu de modèles de 4 800 triangles.

## Un filet de sécurité

Si le rendu reste trop lent malgré ces réglages, un moniteur de performances (drei) baisse la résolution du canvas. Il ne s’active qu’une fois la scène prête : la compilation du premier affichage ne le déclenche pas par erreur.

## Le chargement

- **Une affiche** remplace la scène pendant le chargement, avec une version par format d’écran.
- **La scène 3D** est chargée en différé, après l’affichage de la page.
- **Les captures** des projets sont en WebP et ne se chargent qu’au moment de les voir.
- **La police** est servie par le site et préchargée.
- **La musique** (3,6 Mo, MP3 128 kbit/s) n’est téléchargée qu’à l’activation du son.
- **Pas de flou d’arrière-plan** (`backdrop-filter`) : les panneaux ont des fonds opaques, beaucoup moins coûteux à afficher par-dessus une scène 3D animée.
- **Les programmes WebGL** sont compilés avant le premier trajet, pour éviter les saccades à la première apparition d’un objet.
