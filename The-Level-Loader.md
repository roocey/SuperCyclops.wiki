Super Cyclops uses Quill18's Level Loader script to automatically place prefabs based on an image file. Each pixel and its associated colors are used to generate a prefab object within the level.

The Level Loader loads image data from /Assets/StreamingAssets. An image must be defined explicitly in the scene it is meant to represent. For example, a scene that is meant to be level 2-2 might associate with the image file "Level 2-2.png". In this case, the Level Loader must be told to load "Level 2-2.png".

All images used for levels should use the ".png" format for optimal color recognition. 

The purpose of this page is to detail every color code to object association. The format is "Color : (R, G, B) : Object". Assume all objects use a transparency value of 255 unless otherwise noted. Also note that "empty" tiles (e.g., air) are fully transparent pixels in the image file.

Black : (0, 0, 0) : "Ground" Top Prefab (where "Ground" is grass, snow, planet, mushroom, etc)  
White : (255, 255, 255) : "Ground" Fill Prefab  
Green : (0, 255, 0) : Player Prefab (where the player spawns)  
Blue : (0, 0, 255) : Lethal Environmental Hazard (water, lava, etc)  
Cyan : (0, 255, 255) : Prop (bushes, grass, etc)  
Yellow : (255, 255, 0) : Coin  
Pink : (255, 0, 255) : Goal Prefab (the flag)  


