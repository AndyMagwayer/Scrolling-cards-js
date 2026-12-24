# Scrolling-cards-js

## Changing scroll distance and animation distance are separate

In [script.js](script.js), `end: "+=3000"` sets the length of the pinned scroll region while the card timeline length depends on the number of items and `spacing`. If embedding the gallery in a shorter or longer page, adjust the scroll distance independently of the card timeline; compare the effort needed to advance one card using the mouse wheel with the distance advanced by a single Next click.
