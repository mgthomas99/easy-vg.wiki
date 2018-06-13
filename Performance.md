https://github.com/ajstarks/openvg/issues/57

Easy-VG uses immediate rendering when drawing shapes. This means: a call to `evgCircle(...)` will perform the following steps:

   1. Create a new path.
   2. Fill the path with vertices that form the desired circle.
   3. Render the path to the screen.
   4. Destroy the path.

This is a very expensive operation when you want to do it, say, 60 times per second. 

To improve performance, consider using `evgCreatePath(...)` and `evgDrawPath(...)` as these will allow you to create a single path and render it to the screen as many times as you need.

There are plans to optimise this.
