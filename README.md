# Scrolling-cards-js

## How input drives the animation

[`script.js`](script.js) sends both button presses through `scrubTo()`: Next adds one `spacing` unit and Previous subtracts it. The same animation timeline is tied to ScrollTrigger, which wraps forward and backward at the limits. If the gallery jumps at a loop boundary, inspect `wrapForward()` and `wrapBackward()` before changing card markup.
