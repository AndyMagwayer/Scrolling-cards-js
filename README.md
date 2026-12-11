# Scrolling-cards-js

## Change the gallery without breaking its controls

[`index.html`](index.html) separates the `.cards` list from the `.actions` group. Keep `prev` and `next` outside the cards when inserting a new item. Then test advancing from the first visible card and returning from the last rather than assuming the updated item is reachable.
