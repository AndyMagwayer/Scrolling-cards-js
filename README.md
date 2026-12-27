# Scrolling-cards-js

## Check hit testing on visually hidden cards

The loop builder in [script.js](script.js) gives every card `opacity: 0` and `scale: 0` initially, then animates scale, opacity and stacking. It does not change keyboard focus or accessibility exposure. If cards become interactive, synchronize their focusability with the visible selection rather than assuming opacity hides controls from assistive technology. Test Tab through the gallery after a transition.
