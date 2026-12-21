# Scrolling-cards-js

## Check pause state before editing the loop

The gallery builds `rawSequence` as a paused timeline; the scrolling logic scrubs the seamless timeline rather than playing each card from a standalone click. When debugging in DevTools, avoid treating the paused source timeline as a failure. Observe changes in the scrubbed playhead instead.
