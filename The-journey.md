# The journey

[Français](Le-voyage) · **English**

## Loading and the boarding window

1. The page opens on a **poster** of the scene’s first shot, chosen for the screen: computer, portrait tablet or phone. There is never a blank screen.
2. A **boarding window**, already in the HTML, says the train is getting ready, with an animated bar. On computers and tablets it sits above the ride button. On phones it covers the row of round buttons, just above the stops panel, and moves up on short screens so it is visible as soon as the page opens.
3. React starts, then the 3D scene loads lazily so the page shows first.
4. Before the first trip, every WebGL program is compiled, including those of the lake reflection. The train does not stutter when an object appears for the first time.
5. When everything is ready, the poster fades out, the ride button turns on and the window shows “All set — All aboard!” with a large **Set off** button. It starts the ride and the sound. An “I’d rather scroll” link closes the window, which also leaves as soon as the visitor scrolls, picks a stop or opens a project.
6. If WebGL is unavailable, a message replaces the scene and the projects stay available further down.

## The track and scrolling

The track is a 512 m Catmull-Rom curve whose two ends disappear into the mountain: a tunnel to the west, at the departure, and a return tunnel to the east, after the last station. The train’s position is a number between 0 and 1 along this curve, shared by the interface and the scene. Stations, camera shots and scenery are placed **in metres** along the track: extending the line moves nothing that already exists.

| Station | Position on the track |
|---|---|
| The departure | 58 m |
| Distopia — the valley cinema | 131 m |
| Tartiflette Express — the Savoyard restaurant | 233 m |
| Carnet de rando — the trailhead | 334 m |
| Refuge LMS — the hut of possibilities | 436 m |

ScrollTrigger (GSAP) pins the journey section, eight screens tall (seven on screens 760 px wide or less), and turns scrolling into the train’s position. Scrolling back up moves the train backwards.

## The camera

The camera follows **18 shots**, each tied to a position on the journey. Each shot is an offset from the train: wide in the valley, closer near the stations. The camera moves smoothly from one shot to the next, and a jump of more than 43.6 m, such as a direct link, happens instantly. Narrow screens have their own framings, leaving room for the station card under the scene.

## The automatic ride

The ▷ button, or **Set off**, computes a **speed plan** for the rest of the journey:

- a cruising speed of **5.5 m/s** between stations;
- slowing down to **1.8 m/s** in **each stop’s zone**, 17 m before and after the station;
- speeding up again after the station, and a full stop at Refuge LMS.

Each segment has a constant acceleration, with an exact speed at each end: the motion is continuous, without jolts. A full ride takes about **1 min 30**. Resumed in the middle of a station zone, it also leaves smoothly. The page scrolls along with the train to stay in sync.

## Trips to a station

Choosing a stop in the route panel takes the train straight to it, in 3.5 to 22 seconds depending on the distance. On arrival, the project page opens. Escape stops a trip under way.

## The station card

- Between two stations, it announces the **next stop** and offers to go straight there.
- On arrival, it shows **Discover this project** and stays until the train has left the stop’s zone.
- During the ride, it follows the station zones, with a slower fade.

## The project pages

“Discover this project” pauses the ride and opens the page in a native `<dialog>`; closing it resumes the ride. The page address changes (`#distopia`, `#tartiflette-express`, `#carnet-de-rando`, `#refuge-lms`): a direct link opens the portfolio on that project’s page.
