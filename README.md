# Scrolling-cards-js

## Correct invalid shadow color declarations

In [main.css](main.css), the button's normal `box-shadow` ends in `414141` and its hover shadow ends in `fefefe`, both missing the leading `#`. These declarations cannot provide the intended color. When adjusting the button appearance, use valid color tokens and compare the computed shadow in normal and hover states separately from the gallery's GSAP logic.
