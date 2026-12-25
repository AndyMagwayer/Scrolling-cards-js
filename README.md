# Scrolling-cards-js

## An empty card list is not a valid timeline

The loop builder in [script.js](script.js) calculates `index = i % items.length` while generating overlapping animations. With no `.cards li` elements, the modulo is undefined (`NaN`) and no valid animation target exists. If replacing the fixed sample cards with data, defer initialization until at least one card is available and present an explicit empty state instead.
