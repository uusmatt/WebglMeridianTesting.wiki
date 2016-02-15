Welcome to the WebglMeridianTesting wiki!

At the moment this is just a test project to load a Roo File from Meridian 59 and render it in Webgl Using Three.js.

It uses a basic Three.js "Fly Around" movement library currently, (Simply move the mouse around the screen and the view will rotate in that direction), Left click to move forwards, right click to move back (If you cant find the room, look directly down and right click to zoom out till you see it)

Currently there are several key issues with the code, and these are described below.

* The UV mapping is not correct in the V portion of the walls.

* both the U and V portion of the floors / Ceilings have issues (Flat floors / ceilings seem to be ok other than the texture offsets are incorrect, and the sloped floors / ceilings have texture stretching / distortion).

* Transparent textures dont always render in the correct order, this seems to be an issue with Webgl / Three.js. The solution may be to calculate the correct order in the rendering loop and re-set the Depth settings correctly for the transparent textures according to some Stack Overflow posts, although i have not explored this as such.

