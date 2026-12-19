# Scrolling-cards-js

## Distinguish animation failures from cards clipped by layout

[main.css](main.css) hides overflow around the gallery; the cards use fixed `rem` sizing. When embedding in a short container, inspect whether the active card is present but clipped by its parent before adjusting the ScrollTrigger loop. Test the controls and visible card at the same viewport height.
