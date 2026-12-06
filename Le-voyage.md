# Le voyage

## Le chargement

1. La page s’ouvre sur une **affiche** du premier plan de la scène, choisie selon l’écran : ordinateur, tablette en portrait ou téléphone. Il n’y a jamais d’écran vide.
2. React démarre, puis la scène 3D est chargée en différé pour ne pas bloquer l’affichage.
3. Avant le premier trajet, tous les programmes WebGL sont compilés, y compris ceux du reflet du lac. Le train ne saccade pas quand un objet apparaît pour la première fois.
4. Quand tout est prêt, l’affiche s’efface en fondu et le bouton de promenade s’active.
5. Si WebGL n’est pas disponible, un message remplace la scène et les projets restent accessibles plus bas.

## La voie et le défilement

La voie est une courbe Catmull-Rom. La position du train est un nombre entre 0 et 1 le long de cette courbe, partagé entre l’interface et la scène. Les gares sont des positions fixes :

| Gare | Position |
|---|---|
| Le départ | 0,16 |
| Distopia — le cinéma de la vallée | 0,36 |
| Tartiflette Express — le restaurant savoyard | 0,64 |
| Refuge LMS — le refuge des possibles | 0,92 |

ScrollTrigger (GSAP) épingle la section du voyage et convertit le défilement en position du train. Remonter la page fait reculer le train.

## La caméra

La caméra suit une suite de plans, chacun calé sur une position du trajet. Chaque plan est un décalage par rapport au train : larges dans la vallée, plus serrés à l’approche des gares. La caméra passe d’un plan à l’autre en douceur. Les écrans étroits ont leurs propres cadrages, pour laisser la place à la carte de gare sous la scène.

## La promenade automatique

Le bouton ▷ calcule un **plan de vitesse** pour tout le reste du trajet :

- vitesse de croisière entre les gares ;
- ralentissement dans la **zone de chaque escale**, 17 unités avant et après la gare ;
- réaccélération en sortie de gare.

Chaque segment a une accélération constante, avec une vitesse exacte à chaque extrémité : le mouvement est continu, sans à-coups. Une promenade reprise en pleine zone de gare repart elle aussi en douceur. La page défile en même temps que le train pour rester synchronisée.

## La carte de gare

- Entre deux gares, elle annonce le **prochain arrêt** et propose de le rejoindre directement.
- À l’arrivée, elle affiche **Découvrir ce projet** et reste affichée jusqu’à ce que le train ait quitté la zone de l’escale.
- Pendant la promenade, elle suit les zones de gare, avec un fondu plus lent.

## Les fiches projet

« Découvrir ce projet » arrête la promenade et ouvre la fiche dans un `<dialog>` natif. L’adresse de la page change (`#distopia`, `#tartiflette-express`, `#refuge-lms`) : un lien direct ouvre le portfolio sur la fiche du projet.
