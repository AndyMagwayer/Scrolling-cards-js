# Scrolling-cards-js

## Inspect the scroll-to-card snap coordinates on mixed inputs

[`script.js`](script.js) derives the snap value from `(iteration + self.progress) * seamlessLoop.duration()` and stores the target in `scrub.vars.totalTime`. Next and Previous then add or subtract `spacing` from that target, not from the currently displayed interpolated playhead. In a configured test gallery, click Next during the half-second scrub then immediately reverse with the wheel. Compare the snapped target with the visible card; preserve this distinction when introducing a carousel status label.
