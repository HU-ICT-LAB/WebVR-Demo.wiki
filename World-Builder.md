# Description
 In this game, you will spawn in a random world that you can create things with blocks.

# Known bugs en beperkingen
 There is a bug that you can add an object underground in some places.

## Left hand right hand bug
Explain this bug, that the left hand sometimes places a product and the right hand deletes a product.

## Terrain isn't smooth to the middle
FLORIS

# Specific things (Inleiding, context, decharge en bronnen (APA)) <- Need new title
For this game, we did a lot of specific things that we will explain further in this part of the wiki.

## Perlin Noise
FLORIS

## Terrain generation
FLORIS

## Add objects with right-hand controller
 To be able to add objects to the world we had to add a function to the right-hand controller. To do that we used a method called Raycaster to get the position of where the joystick faced and created a function to get the position from Raycaster and add an object in that position.

## Snap objects together
 To be able to snap objects together we had to add a function to the block so they can snap together. To do that we used the Raycaster method to get the position of the block and make a grid and add a block next to the other block or on top of the other block.


## Delete an object with left-hand controller
