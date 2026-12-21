# Au fil des projets — under the hood

[Français](Home) · **English**

This wiki explains how the portfolio **[Au fil des projets](https://john7440.github.io/portfolio-showcase/en/)** (“Along the projects”) works: a steam train crosses a snowy Alpine valley at night, in 3D, and stops at a station for each of the four projects, Distopia, Tartiflette Express, Carnet de rando and Refuge LMS. The site exists in French and in English.

## Sous la vapeur · Behind the steam

Six 20-second animations in French reveal how the forest, train and snow come to life

[![Preview of the six episodes](https://raw.githubusercontent.com/john7440/portfolio-showcase/main/docs/09-Infographies/apercu.jpg)](https://john7440.github.io/portfolio-showcase/docs/09-Infographies/la-foret-joue-collectif.html)

[**Play the first episode**](https://john7440.github.io/portfolio-showcase/docs/09-Infographies/la-foret-joue-collectif.html) · [All six episodes](Behind-the-steam)

## The pages

- **[[Tech stack|Tech-stack]]**: the tools used and what they do
- **[[The journey|The-journey]]**: loading and the boarding window, from page scrolling to the train’s position, the automatic ride, the camera and the station card
- **[[The 3D scene|The-3D-scene]]**: a landscape generated entirely in code
- **[[Performance]]**: how the site stays smooth on computers, phones and tablets
- **[[Sound]]**: train sounds synthesised in the browser
- **[[Accessibility]]**: reduced motion, keyboard, screen readers and the version without JavaScript
- **[[Languages]]**: the English version, chosen from the browser’s language

## In one sentence

A static **Astro** page carries a **React** island that links scrolling to the train’s position with **GSAP**, while **three.js** draws the valley, the train and the stations, all built in code at load time.
