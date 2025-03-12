![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/fishing_minigame/fishing_game_ow_example.gif)

This feature branch adds a minigame in the style of Stardew Valley's fishing game. The game is oriented horizontally to allow for the greatest pixel width for the minigame area.

I urge you to create your own graphics for this. The included graphics are *fine*, but they are just placeholder images. Creating new graphics allows the minigame to feel better integrated into your specific project, as well as making it feel more personalized. That being said, you are also welcome to use the feature as is.

<details>
    <summary><i>Basic merge instructions:</i></summary>

>   The repo can be found here: [https://github.com/Bivurnum/pokeemerald/tree/fishing-minigame](https://github.com/Bivurnum/pokeemerald/tree/fishing-minigame)
>
>   Enter the following commands into the console:  
>   `git remote add Bivurnum https://github.com/Bivurnum/pokeemerald`  
>   `git pull Bivurnum fishing-minigame`
>
>   If you want to apply the changes manually, you can find the comparison with all of my changes here:  
>   [https://github.com/Bivurnum/pokeemerald/compare/master...fishing-minigame](https://github.com/Bivurnum/pokeemerald/compare/master...fishing-minigame)
</details>

<details>
    <summary><i>Merge instructions for expansion 1.10.0+:</i></summary>

>   The repo can be found here: [https://github.com/Bivurnum/pokeemerald-expansion/tree/fishing-minigame](https://github.com/Bivurnum/pokeemerald-expansion/tree/fishing-minigame)
>
>   Enter the following commands into the console:  
>   `git remote add Biv-expansion https://github.com/Bivurnum/pokeemerald-expansion`  
>   `git pull Biv-expansion fishing-minigame`
>
>   Any 1.11 merge conflicts should be resolved with "Accept both (current first)".
>
>   If you want to apply the changes manually, you can find the comparison with all of my changes here:  
>   [https://github.com/rh-hideout/pokeemerald-expansion/compare/expansion/1.10.0...Bivurnum:pokeemerald-expansion:fishing-minigame](https://github.com/rh-hideout/pokeemerald-expansion/compare/expansion/1.10.0...Bivurnum:pokeemerald-expansion:fishing-minigame)
</details>

## How it Works
When the player uses any fishing rod, they will have to play through this minigame in order to start the battle with the hooked Pokémon. The Pokémon's icon will move around along the horizontal fishing area and the goal is to keep the icon within the bounds of the green fishing bar. The fishing bar naturally wants to move to the left. Holding the A button will move the fishing bar to the right. Momentum and physics are applied to the fishing bar, increasing the difficulty and need for strategy.

The fishing bar will bounce off of the left edge of the fishing area based on the current velocity. It does not bounce off the right edge.

The score meter above the fishing area tells the player how close they are to reeling in the Pokémon. The score constantly increases while the Pokémon icon is within the fishing bar. Otherwise, it constantly decreases. If the score meter fills completely, the minigame is considered a success and the battle will begin. If the score meter gets completely depleted, the Pokémon will escape and no battle will occur.

If the minigame is completed without the Pokémon icon ever being outside the fishing bar, this will be indicated with a unique sound and a small "PERFECT" briefly appearing on screen. In expansion, this is able to increase the chain fishing streak by an extra point.

If the player presses the B button during the minigame, the game will be paused and the player will be asked if they want to let the Pokémon go. Selecting "YES" will immediately end the minigame. Selecting "No" will return to the minigame and unpause.

> Random treasures are planned for the future, but are not yet implemented.

## Fish Behavior
Each species of Pokémon can have its own custom behavior for how the icon moves around the fishing area. These behavior values are defined in the `sFishBehavior` array near the top of the fishing_game.c file. The first three members of this array are the default behaviors for each rod type. If a species does not have its own entry in the array, its behavior will use the default entry for the currently used rod type.

Custom behaviors for all of the vanilla Emerald fishing species are already included. You can change/remove these behaviors as you see fit. You can also add as many additional species behaviors as you want.  
**Any new species entry in the array should be added BELOW the three default behaviors.**

Each entry in the array has 5 main components:
* `.species`: This is the species constant for the Pokémon you want to have this behavior. You should not have multiple behavior entries for the same species.
* `.speed`: This determines how fast you want the icon to travel during a movement. Set `.min` and `.max` to the minimum and maximum allowed speed values. Every movement will choose a random speed between the min and max (inclusive).
* `.distance`: This determines how far you want the icon to travel in a single movement. Set `.min` and `.max` to the minimum and maximum allowed distance values. Every movement will choose a random distance between the min and max (inclusive).
* `.delay`: This determines how much delay you want between movements (in number of frames). Set `.min` and `.max` to the minimum and maximum allowed delay values. A random delay amount between the min and max (inclusive) will be chosen at the end of each movement.
* `.idleMovement`: This determines how active the icon will be during a delay. This presents as a sort of random nudging in random directions. A higher value results in larger nudges.

## Configs and Customization
Useful configs can be found at the top of the fishing_game.h file. These are already documented in the file itself, so I won't list everything here. I'll just give a brief overview of some of the more noteworthy ones:
* `MINIGAME_ON_SEPARATE_SCREEN`: This can set the minigame to be played on a separate screen instead of in the overworld. The game does this automatically (regardless of the config) if the minigame assets could not be loaded in the overworld due to sprite/palette limits.
* `DO_DOTS_GAME_BEFORE_MAIN_GAME`: This determines whether to do the vanilla fishing minigame before the new minigame.
* `PREVENT_FAILURE_IN_DOTS_GAME`: This determines whether the player is allowed to fail the vanilla minigame before the new minigame.
* `VAGUE_FISH_FOR_OBSCURED`: If this is set to `TRUE` or if the Pokémon icon could not be properly loaded, the icon will be the vague fish sprite:  
![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/fishing_minigame/vague_fish.gif)

I designed this minigame to be highly customizable. Each of the constants can be easily changed so the game can work within a custom designed UI. I urge you to play around with these values and create your own layout with custom graphics!

<details>
    <summary><i>Notes for customization:</i></summary>

>   * All of the minigame sprites (other than the Pokémon icon) share the same palette. This is to minimize the number of palette slots that the minigame takes up in the overworld.
>   * The overworld UI image is restricted to using one palette, also to minimize overworld pal slots.
>   * The overworld UI is added to the bg that the text box uses, not its own separate bg.
>   * The fishing bar changes colors based on whether the icon is inside it. These exact colors are determined in the `gBarColors` array in the fishing_game.c file.
</details>

Have fun!

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/fishing_minigame/fishing_game_ow_failure.gif)