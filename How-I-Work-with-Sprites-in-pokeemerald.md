How sprites are handled in the pokeemerald decomp can be a bit intimidating to the uninitiated. I'm going to show you the basics of how I handle sprites by using the code from my [fishing minigame](https://github.com/Bivurnum/pokeemerald-expansion/tree/fishing-minigame) as an example.

# The Image
Because sprites are made up of 8x8 pixel tiles, the image length and width values should be 8, 16, 32, or 64 pixels. The largest a single sprite can be is 64x64.