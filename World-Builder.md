
<img src="https://media.giphy.com/media/Qrq4FXsVNah4brAN8Z/giphy.gif" width="600" height="200" />

# Description

This showcase has been made by Floris Videler (floris.videler@student.hu.nl) and SHAWN voor, achternaam en email!. And we choose to work on a small world builder showcase. This because we think this shows both a lot of components of SD but also some of AI. In this showcase you can walk around in a flat area or a random generated terrain and place or delete blocks to your heart's content. Now this showcase is a sort of game, however this could also be a architects tool to help build and design houses! But for now it's a game to attract new students.

# Features
For this showcase we we added a lot of features which will be shown in this section and will be explained in more details.

## Perlin Noise
**Connected issues:** [Basic world / map generation algorithm](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/10)<br>
We wanted to generate a random terrain, this because else all the worlds would lookalike. But before we could get started on generating random terrain we had to find an algorithm to generate a height map we could turn into a 3D object. We choose Perlin noise. The reason for this is that this is one of the most used terrain generation algorithms and there are the most sources available. This doesn't mean that this makes it an easy algorithm, to get a better understanding we used a lot of blogs and articles: [Understanding Perlin Noise](https://adrianb.io/2014/08/09/perlinnoise.html) & [Perlin Noise: A Procedural Generation Algorithm](https://rtouti.github.io/graphics/perlin-noise-algorithm) are the most used.

After struggling for a while getting the algorithm to work in JavaScript, we got a 2D demo working. You can see this in the image below 

![Perlin noise 2D demo](https://florisvideler.nl/assets/images/inno/perlin.png)

## Terrain generation
**Connected issues:** [Map / world generation algoritme implementeren in A frame](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/11)<br>
Now that we have a 2D map we need to make it a 3D terrain. We can do this by using the 2D map as a height map to create a 3D model. This turned out harder than expected. The plan was to create a plane and edit the vertices as shown on this page [A-frame geometry](https://aframe.io/docs/1.2.0/components/geometry.html). However this wasn't possible anymore, the underlying 3D rendered [Three.js](https://threejs.org/) changed the way vertices can be changed on a plane. This had mostly to do with performance, you can only edit the [buffer](https://github.com/mrdoob/three.js/issues/1717). After getting the hang of this we were able to generate a 3D terrain.

![Perlin noise 3D terrain demo](https://florisvideler.nl/assets/images/inno/3dperlin.png)

## Playable area
**Connected issues:** [Make the game playable in random generated terrain](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/66), [Make generated terrain on playing level](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/65)<br>
As you saw we have a 3D terrain, however we need it to be flat in the middle. This is the area where the player can build or play. As of now we carve out a square, however we did not yet smooth with out to make in fit in with the rest of the terrain. This will add a lot more life to the showcase.
![Terrain with playable area](https://florisvideler.nl/assets/images/inno/terrainwithflat.png)

## [Raycaster](https://aframe.io/docs/1.2.0/components/raycaster.html)
Raycaster is a component that provides line-based intersection testing with a [Raycaster](https://en.wikipedia.org/wiki/Ray_casting).
Raycasting is a method of extending a line from an origin towards a direction to check whether the line intersects with other entities. Using this method helped us to create the functions for add, snap and delete objects.

## [Add objects with right-hand controller](../issues/13)
To be able to add objects to the world we had to add a function to the right-hand controller. To do that we used a method called Raycaster to get the position of where the joystick faced and created a function to get the position from Raycaster and add an object in that position.

![Adding objects](https://user-images.githubusercontent.com/43300849/141296534-759df9e8-c6ae-4d93-b4aa-5e00cd0ad558.png)

## [Snap objects together](../issues/28)
To be able to snap objects together we had to add a function to the block so they can snap together. To do that we used the Raycaster method to get the position of the block and make a grid and add a block next to the other block or on top of the other block.

## [Delete an object with left-hand controller](../issues/26)
After adding objects we wanted to make it possible to remove objects with left-hand controller. To do that we used the Raycaster method to get the object and remove it from the scene.

# Known bugs and limitations
- There is a bug that you can add an object underground in some places.
- Explain this bug, that the left hand sometimes places a product and the right hand deletes a product.
- The terrain is not smooth towards the middle. [Smooth playing area of random terrain](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/59)
- The terrain is a random color.
