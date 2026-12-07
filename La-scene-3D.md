# La scène 3D

Tout le décor est construit en code au chargement, avec three.js et React Three Fiber. Aucun modèle 3D n’est téléchargé.

## Le relief

- Une grille de terrain détaillée autour de la voie, prolongée jusqu’au brouillard. Le relief est façonné autour de la voie, du lac et des villages : talus, gorges, replats habités.
- Les objets se posent sur les **vrais triangles** dessinés du terrain, pas sur une approximation : maisons, arbres et chemins ne flottent pas et ne s’enfoncent pas.
- Au fond, des crêtes continues avec leurs cols et leur limite de neige, devant un **panorama photographique** des Alpes ([Alps Field](https://polyhaven.com/a/alps_field), CC0).

## La voie et le viaduc

Rails, traverses, ballast et viaduc en pierre suivent la même courbe que le train. Les **171 voussoirs** des arches sont dessinés en un seul appel grâce à un `InstancedMesh`. À l’ouest, la voie s’enfonce dans la montagne par un tunnel au portail en pierre.

## Le train

Une locomotive à vapeur avec son embiellage animé, ses roues ajourées et sa cabine vitrée, suivie de trois voitures. Le phare éclaire la voie devant le train. Les pièces fixes sont regroupées par matériau, pour limiter le nombre d’objets à dessiner.

## Les gares

| Gare | Bâtiment |
|---|---|
| Distopia | Un cinéma Art déco, avec marquise et affiches |
| Tartiflette Express | Un restaurant savoyard, avec sa salle visible à travers les vitres |
| Refuge LMS | Un chalet-refuge, avec balcon et lanterne |

Chaque gare a son parvis, son parking et ses détails. Les trois partagent une seule texture de pierre, dessinée une fois sur un canvas.

## La forêt

Des milliers de conifères instanciés, avec deux niveaux de détail :

- **près de la caméra**, un arbre détaillé d’environ 4 800 triangles, avec de la neige posée sur les branches ;
- **plus loin**, une carte plate pré-rendue à partir du vrai modèle, qui garde sa silhouette et son éclairage.

Le passage de l’un à l’autre se fait par un **fondu tramé** : chaque pixel choisit l’un ou l’autre modèle. Il n’y a donc pas de transparence à trier.

L’ombre d’un arbre en fondu s’estompe avec lui. Sa trame est accrochée au paysage, et non à la carte d’ombres qui suit le train : sans cela, l’ombre scintillait à chaque rafraîchissement. Dans l’ombre du phare, qui suit le train en continu, un arbre en fondu projette son ombre entière ou rien.

## L’eau et l’atmosphère

- **Le lac** reflète la vallée grâce à un miroir planaire, déformé par des rides croisées. Le reflet n’est recalculé que si l’image change.
- **La brume** flotte sur le lac et dans la vallée, et le brouillard estompe le lointain.
- **La neige** tombe dans le champ de la caméra.

## La vie de la vallée

Villages et hameaux suivent les courbes du terrain, avec chapelle, fermes, vergers, clôtures et chemins. Des cerfs et des moutons paissent sur les pentes, et la fumée monte des cheminées.

## La lumière

Un soleil bas projette les ombres, et le ciel froid du soir éclaire les zones d’ombre. La zone d’ombre suit le train **par pas entiers de texel** : les ombres immobiles restent parfaitement immobiles d’un rafraîchissement à l’autre.

Les lumières chaudes des fenêtres et des lampadaires sont limitées à un **budget fixe** : elles sont attribuées aux sources les plus proches du train, et une source ne change qu’une fois éteinte en fondu. Avec un petit budget, comme en mode léger, ce fondu dure une demi-seconde pour passer inaperçu.
