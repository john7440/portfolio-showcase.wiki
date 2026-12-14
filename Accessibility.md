# Accessibility

[Français](Accessibilite) · **English**

## Reduced motion

**Reduced motion** follows the system’s `prefers-reduced-motion` setting and can also be turned on with the ◎ button. In this mode, the train no longer moves when scrolling, trips to a station happen in one jump and the automatic ride is off: the boarding window’s button becomes “Go to the first stop”.

## Keyboard and screen readers

- A skip link leads straight to the projects.
- Escape stops a trip under way.
- When the boarding window closes, focus moves to the ride button instead of getting lost.
- Controls have explicit labels for screen readers, which change with their state.
- Project pages are native `<dialog>` elements: focus enters on opening and returns to where it was on closing.
- Each page declares its language (`lang="fr"` or `lang="en"`) so screen readers pronounce it correctly.

## Without 3D or JavaScript

- If WebGL is unavailable, a message replaces the scene. The projects stay available further down the page.
- Without JavaScript, the journey section is hidden and the projects stay readable with their links.
