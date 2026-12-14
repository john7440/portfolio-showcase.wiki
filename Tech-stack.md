# Tech stack

[Français](Technologies) · **English**

| Role | Technology | Use |
|---|---|---|
| Site | [Astro 6](https://astro.build) | Generates two static HTML pages from one template: French at the root, English under `/en/`. The project content is already in the HTML: it stays readable without JavaScript and by search engines |
| Interface | [React 19](https://react.dev) | A single interactive island, loaded at once: the journey, the boarding window, the station card, the controls and the project pages |
| 3D | [three.js](https://threejs.org) r180 | WebGL rendering of the landscape, the train, the stations, the water and the light |
| Declarative 3D | [React Three Fiber 9](https://r3f.docs.pmnd.rs) and [drei 10](https://github.com/pmndrs/drei) | The scene is written as React components. drei provides the performance monitor that adjusts the resolution |
| Animation | [GSAP 3](https://gsap.com) and ScrollTrigger | Links scrolling to the train’s position and animates the trips |
| Sound | Web Audio API | Synthesised train sounds, valley reverb, music |
| Language | TypeScript 5.9 | All the application code, checked by `astro check` |
| Tests | `node:test` | 47 unit tests of the logic that does not depend on rendering, run in a few seconds: terrain and track, sound, warm lights, speed plan, forest, scene preparation |
| Font | DM Sans ([Fontsource](https://fontsource.org)), Georgia | Served by the site itself, with no call to an outside service |
| Images | WebP | Opening posters and project screenshots |

## What is not downloaded

No 3D model and no scenery texture is downloaded: the terrain, the trees, the viaduct, the train and the stations are built in code at load time. The only files outside the page are the sky panorama, the music (only when sound is on) and the interface images.

## Publishing

Astro builds the site into static files (`index.html` and `en/index.html`), published as is by GitHub Pages from the `main` branch of this repository. Every file path goes through a function that adds the site’s prefix, so the site works under `/portfolio-showcase/`.
