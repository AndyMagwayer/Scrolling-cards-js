# Scrolling-cards-js

## If the animation never initializes

[The entry page](index.html) requests GSAP as a stylesheet and puts JavaScript inside a script element that already has a `src` attribute. A stylesheet does not execute JavaScript, and the body of a script with `src` is ignored. Before running the gallery in a new page, load GSAP and its ScrollTrigger plugin as scripts before [the local script](script.js).
