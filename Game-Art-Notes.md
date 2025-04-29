## Resolution
All art produced for the game should keep in mind that the game has a base resolution of 320x180 and is then scaled to 1920x1080 or any other needed resolution (if target resolution is not 16:9, edges are cut off).
## Scale translation to in game
All info applies to 1920x1080, other resolutions may vary:
1 unity unit corresponds to 16px on screen, so a 16x16 square of pixels should be exactly 1x1 units big.
## Camera Scaling
Main Camera in game is set to Orthographic, size parameter is set to 5.625 (why?: Unity 2d camera size corresponds to 1/2 of the camera display height in units, e.g. a 10 unit high camera would have a size of 5. Since we we want a 180px high camera height, and each unit is 16px, 180 / 16 = 11.25, which we divide by 2 to get 11.25 / 2 = 5.625)