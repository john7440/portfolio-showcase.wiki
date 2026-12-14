# Languages

[Français](Langues) · **English**

The portfolio exists in **French**, at the site’s root, and in **English**, under [`/en/`](https://john7440.github.io/portfolio-showcase/en/). Both pages are generated at build time from the same template: each one is complete in the HTML, readable without JavaScript and indexed in its own language.

## The automatic choice

On a first visit, a small script at the top of the French page looks at the browser’s preferred language. If it is not French, it sends the visitor to the English version, keeping a project link (`#distopia`…). Every other language therefore gets English.

Search engine crawlers are not redirected. `hreflang` links (`fr`, `en` and `x-default`) tie the two versions together for search engines.

## The FR / EN switch

A **FR / EN** button in the header goes from one version to the other. The choice is kept in the browser and then wins over the browser’s language, on both pages.

## What is translated

- the whole interface: header, home, boarding window, station cards, stops panel, messages and screen reader labels;
- the four project pages, including the screenshot descriptions.

Project names, the signs drawn in the 3D scene and the application screenshots stay in French. In English, the project pages say when an application is in French.
