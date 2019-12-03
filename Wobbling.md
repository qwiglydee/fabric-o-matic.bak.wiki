When yarns are relatively thin they wobble across their length. 

![wobbling](images/wobbling.jpg)

Obviously, both edges of a single yarn wobble synchronously. That requires that coordinate distortion should be the same across the stripe, but vary along it's length. 

This can be achieved using 'Snap' operation with step 1.0 along X for warp stripes and along Y for weft stripes.
Maximal amplitude without gouing out of weaving cell is `0.5 * (1-thickness)`.

![wobbling](images/wobbling_nodes.png)