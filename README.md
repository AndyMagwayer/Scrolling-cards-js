# Scrolling-cards-js

## Keep the library-specific loop workaround isolated

Inside `buildSeamlessLoop()` in [script.js](script.js), `onRepeat` mutates `_tTime` and reads `_time` and `_dur`; those are internal GSAP fields. The inline comment identifies a legacy GSAP repeat edge case. When upgrading the dependency, test a complete forward and reverse loop with the workaround isolated rather than treating those underscored fields as a stable public API.
