# The 3D scene

[Français](La-scene-3D) · **English**

All the scenery is built in code at load time, with three.js and React Three Fiber. No 3D model is downloaded.

## The terrain

- A detailed terrain grid around the track, extended to the fog. The relief is shaped around the track, the lake and the villages: embankments, gorges, inhabited terraces.
- Objects sit on the terrain’s **actual drawn triangles**, not on an approximation: houses, trees and paths neither float nor sink.
- In the distance, continuous ridges with their passes and snow line, in front of a **photographic panorama** of the Alps ([Alps Field](https://polyhaven.com/a/alps_field), CC0).

## The track and the viaduct

Rails, sleepers (one every 50 cm) and ballast follow the same curve as the train. The stone viaduct runs from 18 to 76 m over 9 arches: its **171 voussoirs** are drawn in a single call thanks to an `InstancedMesh`. At each end of the line, the track disappears into the mountain through a tunnel with a masonry portal, in a cutting dug into the rock with its blocks and outcrops.

## The train

A steam locomotive with animated running gear, open-spoked wheels and a glazed cab, followed by three carriages. The headlight lights the track ahead. Fixed parts are grouped by material, to limit the number of objects to draw.

## The stations

| Station | Building |
|---|---|
| Distopia | An Art Deco cinema, with a canopy and posters |
| Tartiflette Express | A Savoyard restaurant, its dining room visible through the windows |
| Carnet de rando | A trailhead shelter, with its signpost and map |
| Refuge LMS | A mountain-hut chalet, with a balcony and a lantern |

Each station has its forecourt, its car park and its details. All four share a single stone texture, drawn once on a canvas.

## The forest

The forest holds about **2,000 fir trees**. Each one is a model of about **600 triangles**: seven tiers of branches with snow resting on them. These large surfaces stay steady on screen and in the shadow map, where thousands of thin needles would flicker. Three models are enough: each tree is turned, scaled and tinted differently, and all the trees of one model are drawn by **instancing**.

The forest is cut into **90 m stretches**: those outside the camera’s view and the shadow map are not drawn. Lines of sight cap the height of the trees so that none hides the train.

Only the trees close to the train cast a real shadow. It fades out between **26 and 38 m** with a dither tied to the landscape, not to the shadow map that follows the train: otherwise the shadow flickered at every refresh. Further away, a soft dark round at the foot of each tree stands in for it, in a single draw call for the whole forest.

## Water and atmosphere

- **The lake** reflects the valley with a planar mirror, distorted by crossing ripples. The reflection is only recomputed when the picture changes.
- **Mist** hangs over the lake and in the valley. Fog from 38 to 185 m blurs the distance, and anything entirely beyond it is no longer drawn.
- **Snow** falls in front of the camera: 1,800 flakes, 700 on screens narrower than 760 px. They are on a layer the mirror’s camera does not see, so they are not reflected in the lake.

## Life in the valley

Villages and hamlets follow the lie of the land, with a chapel, farms, orchards, fences and paths. Deer and sheep graze on the slopes, and smoke rises from the chimneys.

## The light

The scene is set at night: the moon, the only light that casts shadows, and a cold sky light the valley. The shadow area follows the train **in whole texel steps**: shadows that do not move stay perfectly still from one refresh to the next.

The warm lights of windows and street lamps are limited to a **fixed budget**: they go to the sources closest to the train, and a light only changes source after fading out. With a small budget, as in light mode, this fade lasts half a second so it goes unnoticed.
