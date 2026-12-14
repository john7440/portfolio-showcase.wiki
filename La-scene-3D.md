# La scène 3D

**Français** · [English](The-3D-scene)

Tout le décor est construit en code au chargement, avec three.js et React Three Fiber. Aucun modèle 3D n’est téléchargé.

## Le relief

- Une grille de terrain détaillée autour de la voie, prolongée jusqu’au brouillard. Le relief est façonné autour de la voie, du lac et des villages : talus, gorges, replats habités.
- Les objets se posent sur les **vrais triangles** dessinés du terrain, pas sur une approximation : maisons, arbres et chemins ne flottent pas et ne s’enfoncent pas.
- Au fond, des crêtes continues avec leurs cols et leur limite de neige, devant un **panorama photographique** des Alpes ([Alps Field](https://polyhaven.com/a/alps_field), CC0).

## La voie et le viaduc

Rails, traverses (une tous les 50 cm) et ballast suivent la même courbe que le train. Le viaduc en pierre s’étend de 18 à 76 m, sur 9 arches : ses **171 voussoirs** sont dessinés en un seul appel grâce à un `InstancedMesh`. À chaque bout de la ligne, la voie s’enfonce dans la montagne par un tunnel au portail maçonné, dans une tranchée creusée dans la roche avec ses blocs et ses affleurements.

## Le train

Une locomotive à vapeur avec son embiellage animé, ses roues ajourées et sa cabine vitrée, suivie de trois voitures. Le phare éclaire la voie devant le train. Les pièces fixes sont regroupées par matériau, pour limiter le nombre d’objets à dessiner.

## Les gares

| Gare | Bâtiment |
|---|---|
| Distopia | Un cinéma Art déco, avec marquise et affiches |
| Tartiflette Express | Un restaurant savoyard, avec sa salle visible à travers les vitres |
| Carnet de rando | Un abri de départ de sentiers, avec son poteau indicateur et sa carte |
| Refuge LMS | Un chalet-refuge, avec balcon et lanterne |

Chaque gare a son parvis, son parking et ses détails. Les quatre partagent une seule texture de pierre, dessinée une fois sur un canvas.

## La forêt

La forêt compte environ **2 000 sapins**. Chacun est un modèle d’environ **600 triangles** : sept étages de branches avec la neige posée dessus. Ces grandes surfaces restent stables à l’écran comme dans la carte d’ombres, là où des milliers d’aiguilles fines scintilleraient. Trois modèles suffisent : chaque arbre est tourné, agrandi et teinté différemment, et tous ceux d’un même modèle sont dessinés par **instanciation**.

La forêt est découpée en **tronçons de 90 m** : ceux qui sortent du champ de la caméra et de la carte d’ombres ne sont pas dessinés. Des lignes de visée limitent la hauteur des sapins pour qu’aucun ne cache le train.

Seuls les sapins proches du train projettent une vraie ombre. Elle s’efface entre **26 et 38 m** grâce à une trame accrochée au paysage, et non à la carte d’ombres qui suit le train : sans cela, l’ombre scintillait à chaque rafraîchissement. Plus loin, un rond sombre et flou au pied de chaque arbre la remplace, en un seul appel de dessin pour toute la forêt.

## L’eau et l’atmosphère

- **Le lac** reflète la vallée grâce à un miroir planaire, déformé par des rides croisées. Le reflet n’est recalculé que si l’image change.
- **La brume** flotte sur le lac et dans la vallée. Un brouillard de 38 à 185 m estompe le lointain, et tout ce qui se trouve entièrement au-delà n’est plus dessiné.
- **La neige** tombe dans le champ de la caméra : 1 800 flocons, 700 sur les écrans de moins de 760 px. Ils sont sur un calque que la caméra du miroir ne voit pas : ils ne se reflètent pas dans le lac.

## La vie de la vallée

Villages et hameaux suivent les courbes du terrain, avec chapelle, fermes, vergers, clôtures et chemins. Des cerfs et des moutons paissent sur les pentes, et la fumée monte des cheminées.

## La lumière

La scène est nocturne : la lune, seule lumière qui projette des ombres, et un ciel froid éclairent la vallée. La zone d’ombre suit le train **par pas entiers de texel** : les ombres immobiles restent parfaitement immobiles d’un rafraîchissement à l’autre.

Les lumières chaudes des fenêtres et des lampadaires sont limitées à un **budget fixe** : elles sont attribuées aux sources les plus proches du train, et une source ne change qu’une fois éteinte en fondu. Avec un petit budget, comme en mode léger, ce fondu dure une demi-seconde pour passer inaperçu.
