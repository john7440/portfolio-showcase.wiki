# Le voyage

**Français** · [English](The-journey)

## Le chargement et la fenêtre d’embarquement

1. La page s’ouvre sur une **affiche** du premier plan de la scène, choisie selon l’écran : ordinateur, tablette en portrait ou téléphone. Il n’y a jamais d’écran vide.
2. Une **fenêtre d’embarquement**, présente dès le HTML, annonce « Le train se prépare… » avec une barre animée. Sur ordinateur et tablette, elle se tient au-dessus du bouton de promenade. Sur téléphone, elle recouvre la rangée de boutons ronds, juste au-dessus du panneau des escales, et remonte sur les écrans courts pour être visible dès l’arrivée.
3. React démarre, puis la scène 3D est chargée en différé pour ne pas bloquer l’affichage.
4. Avant le premier trajet, tous les programmes WebGL sont compilés, y compris ceux du reflet du lac. Le train ne saccade pas quand un objet apparaît pour la première fois.
5. Quand tout est prêt, l’affiche s’efface en fondu, le bouton de promenade s’active et la fenêtre affiche « Tout est prêt — En voiture ! » avec un grand bouton **Partir en voyage**. Il lance la promenade et le son. Un lien « Je préfère faire défiler » ferme la fenêtre, qui disparaît aussi dès que le visiteur fait défiler la page, choisit une escale ou ouvre un projet.
6. Si WebGL n’est pas disponible, un message remplace la scène et les projets restent accessibles plus bas.

## La voie et le défilement

La voie est une courbe Catmull-Rom de **512 m**, dont les deux bouts s’enfoncent dans la montagne : un tunnel à l’ouest, au départ, et un tunnel de retour à l’est, après la dernière gare. La position du train est un nombre entre 0 et 1 le long de cette courbe, partagé entre l’interface et la scène. Les gares, les plans de caméra et les éléments du décor sont placés **en mètres** le long de la voie : prolonger la ligne ne déplace rien de ce qui existe.

| Gare | Position sur la voie |
|---|---|
| Le départ | 58 m |
| Distopia — le cinéma de la vallée | 131 m |
| Tartiflette Express — le restaurant savoyard | 233 m |
| Carnet de rando — le départ des sentiers | 334 m |
| Refuge LMS — le refuge des possibles | 436 m |

ScrollTrigger (GSAP) épingle la section du voyage, haute de huit écrans (sept sur les écrans de 760 px de large ou moins), et convertit le défilement en position du train. Remonter la page fait reculer le train.

## La caméra

La caméra suit **18 plans**, chacun calé sur une position du trajet. Chaque plan est un décalage par rapport au train : larges dans la vallée, plus serrés à l’approche des gares. La caméra passe d’un plan à l’autre en douceur, et un saut de plus de 43,6 m, comme un lien direct, se fait instantanément. Les écrans étroits ont leurs propres cadrages, pour laisser la place à la carte de gare sous la scène.

## La promenade automatique

Le bouton ▷, ou **Partir en voyage**, calcule un **plan de vitesse** pour tout le reste du trajet :

- vitesse de croisière de **5,5 m/s** entre les gares ;
- ralentissement jusqu’à **1,8 m/s** dans la **zone de chaque escale**, 17 m avant et après la gare ;
- réaccélération en sortie de gare, et arrêt complet au Refuge LMS.

Chaque segment a une accélération constante, avec une vitesse exacte à chaque extrémité : le mouvement est continu, sans à-coups. Une promenade complète dure environ **1 min 30**. Reprise en pleine zone de gare, elle repart elle aussi en douceur. La page défile en même temps que le train pour rester synchronisée.

## Les trajets vers une gare

Choisir une escale dans le panneau d’itinéraire emmène le train directement jusqu’à elle, en 3,5 à 22 secondes selon la distance. À l’arrivée, la fiche du projet s’ouvre. Échap arrête un trajet en cours.

## La carte de gare

- Entre deux gares, elle annonce le **prochain arrêt** et propose de le rejoindre directement.
- À l’arrivée, elle affiche **Découvrir ce projet** et reste affichée jusqu’à ce que le train ait quitté la zone de l’escale.
- Pendant la promenade, elle suit les zones de gare, avec un fondu plus lent.

## Les fiches projet

« Découvrir ce projet » met la promenade en pause et ouvre la fiche dans un `<dialog>` natif ; la refermer relance la promenade. L’adresse de la page change (`#distopia`, `#tartiflette-express`, `#carnet-de-rando`, `#refuge-lms`) : un lien direct ouvre le portfolio sur la fiche du projet.
