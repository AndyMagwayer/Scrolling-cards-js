# Scrolling-cards-js

## Spacing sets density and loop overlap together

In [script.js](script.js), spacing determines the timeline snap increment and `Math.ceil(1 / spacing)` determines how many items overlap the loop seam. If adapting the gallery to show cards at a different density, test both the alignment of the settled frame and the amount of overlap around the seam.
