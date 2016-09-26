Super Cyclops uses Quill18's Level Loader script to automatically place prefabs based on an image file. Each pixel and its associated colors are used to generate a prefab object within the level.

The purpose of this page is to detail every color code to object association. The format is "(R, G, B) : Object". Assume all objects use a transparency value of 255 unless otherwise noted. Also note that "empty" tiles (e.g., air) are fully transparent pixels in the image file.

(0, 0, 0) : "Ground" Top Prefab (where "Ground" is grass, snow, planet, mushroom, etc)  

(255, 255, 255) : "Ground" Fill Prefab  

(0, 255, 0) : Player Prefab (where the player spawns)  

(0, 0, 255) : Lethal Environmental Hazard (water, lava, etc)  

(0, 255, 255) : Prop (bushes, grass, etc)  

(255, 255, 0) : Coin  

(255, 0, 255) : Goal Prefab (the flag)  


