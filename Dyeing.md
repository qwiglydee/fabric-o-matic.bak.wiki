Naturally or manually woven fabric do not have printed ornaments. Instead they use yarns of different colors.
That requires that texture color should be aligned with stripes frequency, and the pattern should be repeated after some number of stripes. 

![dyeing](images/dyeing.jpg)

A way to achieve it is to divide vector by W (number of stripes in pattern), taking fracture and put it through color ramp with points aligned with `1/W`. For instance, if to divide by 100, then ramp from 0.01 to 0.02 should match single stripe.

Unfortunately, computers in general are very bad with decimal numbers, and using values like 0.01 will not get them precisely aligned with stripes. However, it works good with powers of 2, such as 8, 16, 32, 64, 128 (but the `ColorRamp` is limited to 32 points).
Fortunately, Blender allows us to enter expressions like 5/64 into inputs.

![dyeing](images/dyeing_nodes.png)
