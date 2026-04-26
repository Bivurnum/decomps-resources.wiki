![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/fishing_minigame/fishing_game_ow_example.gif)

This feature branch adds a minigame in the style of Stardew Valley's fishing game. The game is oriented horizontally to allow for the greatest pixel width for the minigame area.

I urge you to create your own graphics for this. The included graphics are *fine*, but they are just placeholder images. Creating new graphics allows the minigame to feel better integrated into your specific project, as well as making it feel more personalized. That being said, you are also welcome to use the feature as is.

<details>
    <summary><i>Merge instructions for pret:</i></summary>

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
    <summary><i>Merge instructions for expansion 1.14.0:</i></summary>

>   The repo can be found here: [https://github.com/Bivurnum/pokeemerald-expansion/tree/fishing-minigame](https://github.com/Bivurnum/pokeemerald-expansion/tree/fishing-minigame)
>
>   Enter the following commands into the console:  
>   `git remote add Biv-expansion https://github.com/Bivurnum/pokeemerald-expansion`  
>   `git pull Biv-expansion fishing-minigame`
</details>

<details>
    <summary><i>Merge instructions for expansion 1.10.0 thru 1.12.0:</i></summary>

>   The repo can be found here: [https://github.com/Bivurnum/pokeemerald-expansion/tree/fishing-minigame-1.10.0](https://github.com/Bivurnum/pokeemerald-expansion/tree/fishing-minigame-1.10.0)
>
>   Enter the following commands into the console:  
>   `git remote add Biv-expansion https://github.com/Bivurnum/pokeemerald-expansion`  
>   `git pull Biv-expansion fishing-minigame-1.10.0`
>
>   Any merge conflicts should be resolved with "Accept both (current first)".
</details>

## How it Works
When the player uses any fishing rod, they will have to play through this minigame in order to start the battle with the hooked Pokémon. The Pokémon's icon will move around along the horizontal fishing area and the goal is to keep the icon within the bounds of the green fishing bar. The fishing bar naturally wants to move to the left. Holding the A button will move the fishing bar to the right. Momentum and physics are applied to the fishing bar, increasing the difficulty and need for strategy.

The fishing bar will bounce off of the left edge of the fishing area based on the current velocity. It does not bounce off the right edge.

The score meter above the fishing area tells the player how close they are to reeling in the Pokémon. The score constantly increases while the Pokémon icon is within the fishing bar. Otherwise, it constantly decreases. If the score meter fills completely, the minigame is considered a success and the battle will begin. If the score meter gets completely depleted, the Pokémon will escape and no battle will occur.

If the minigame is completed without the Pokémon icon ever being outside the fishing bar, this will be indicated with a unique sound and a small "PERFECT" briefly appearing on screen. In expansion, this is able to increase the chain fishing streak by an extra point.

If the player presses the B button during the minigame, the game will be paused and the player will be asked if they want to let the Pokémon go. Selecting "YES" will immediately end the minigame. Selecting "No" will return to the minigame and unpause.

## Fish Behavior
Each species of Pokémon can have its own custom behavior for how the icon moves around the fishing area. These behavior values are defined in the  include/fishing_game_species_behavior.h file. The first three members of this array are the default behaviors for each rod type. If a species does not have its own entry in the array, its behavior will use the default entry for the currently used rod type.

Custom behaviors for all of the vanilla Emerald fishing species are already included. You can change/remove these behaviors as you see fit. You can also add as many additional species behaviors as you want.  
**Any new species entry in the array should be added BELOW the three default behaviors.**

Each entry in the array has 5 main components:
* `.species`: This is the species constant for the Pokémon you want to have this behavior. You should not have multiple behavior entries for the same species.
* `.speed`: This determines how fast you want the icon to travel during a movement. Set `.min` and `.max` to the minimum and maximum allowed speed values. Every movement will choose a random speed between the min and max (inclusive).
* `.distance`: This determines how far you want the icon to travel in a single movement. Set `.min` and `.max` to the minimum and maximum allowed distance values. Every movement will choose a random distance between the min and max (inclusive).
* `.delay`: This determines how much delay you want between movements (in number of frames). Set `.min` and `.max` to the minimum and maximum allowed delay values. A random delay amount between the min and max (inclusive) will be chosen at the end of each movement.
* `.idleMovement`: This determines how active the icon will be during a delay. This presents as a sort of random nudging in random directions. A higher value results in larger nudges.

## Random Treasures

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/fishing_minigame/fishing_game_treasure_example.gif)

Every time the minigame is played there is a chance that a random treasure will appear in the fishing area. The treasure has its own score meter that will increase/decrease based on whether it is inside of the fishing bar, just like the fish. If the treasure score meter is filled all the way, the treasure will be "hooked" and the player will obtain the item inside after the battle (whether defeated or ran away). The treasure will be lost if the fish gets away or the minigame is quit.

The default chance that a treasure will appear is 30%, but you can change that value directly in the constants (`DEFAULT_TREASURE_CHANCE`). You can also tie the chance to a var in the configs, so you can change it at will through scripting (`FG_VAR_TREASURE_CHANCE`).

The list of items that a treasure can contain is defined in the include/fishing_game_treasures.h file. Items should be listed in order of rarity (most common first, rarest last). You may change this list however you like. The array can hold many thousands of items if you need it to.

Every treasure picks an "item pool" out of the list of items. If the minigame is succeeded, the treasure will contain one item chosen from this pool. The size of this pool can be changed in the constants (`TREASURE_ITEM_POOL_SIZE`). You can assign a var to manually set an offset for the pool to start from (`FG_VAR_ITEM_RARITY`). For example, if the offset is set to 5, the item pool will contain the set number of items *after* the fifth item in the list (`ITEM_REPEL` through `ITEM_NUGGET` with the default pool size of 14).  
If a var is not set, the offset will be determined by the rod type. The Old Rod's item pool is at the start of the list. The Good Rod's pool's center is at the very middle of the list. The Super Rod's pool is aligned at the very end of the list. 
Here is a visual to help:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/images/fishing_minigame/fishing_treasure_pools.png)

As you can see, each of the three item pools is the exact same size, just with different offsets. They can even overlap. Even if the pool size changes, the general pool offsets for the different rods will remain the same (beginning, middle, and end).

There is a constant (`TREASURE_ITEM_COMMON_WEIGHT`) that determines how likely it is that the treasure item will be chosen from the first half of the current pool, meaning the possible items will be limited to the more common ones. The default is set to `50`, which means the rarer items in the pool will only be available 50% of the time. This is meant to make the rare items that much more difficult to obtain. You can set this value to `0` to disable this functionality.

## Ability Effects
In the vanilla game, fish are easier to reel in during the dots game if the first Pokemon in the player's party has the ability Sticky Hold or Suction Cups. In the spirit of that functionality, I have created a system that allows custom minigame effects based on the ability of the player's first Pokemon.  
In the include/fishing_game_ability_effects.h file, you can add entries to the `sAbilityEffects` array that define what effects you want tied to what abilities. I have already included effects for both Sticky Hold and Suction Cups. You'll notice that there are two entries for each ability. This is because these abilities have been set up to have two effects each, one effect per entry. You can define up to three effects per ability; any more than that will be ignored.  
To see how the system works, let's look at the Sticky Hold entries as an example:

![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/images/fishing_minigame/ability_effects_example.png)

* `.ability`: This is what ability you want this effect to be used for. In this case, `ABILITY_STICKY_HOLD`.
* `.happensWhen`: This allows you to define under what circumstances the effect triggers during the game. The first Sticky Hold ability has `FG_HAPPENS_WHEN_FISH_INSIDE_BAR`, which means this effect will only occur while the fish is within the bounds of the fishing bar. The second effect has `FG_HAPPENS_ALWAYS`, which makes the effect happen at all times during the minigame.
* `.effectType`: This is what kind of effect you want to use for this entry. The first Sticky Hold entry has `FG_EFFECT_FISH_SPEED`, which means this effect will alter how fast the fish will travel during movements.
* `.operand`: This is what mathematical operand you want to use for the modification of the effect. The first Sticky Hold entry has `FG_SUBTRACT` which means the fish's speed will be subtracted by the amount specified in the `.effectAmount` value.
* `.effectAmount`: This is the value that will be applied to the effect type using the specified operand.
* `.hasMoreEffects`: This tells the code whether there are more effect entries further down the list for this ability. The first entry for Sticky Hold has this as `TRUE` because there is another entry for Sticky Hold after it. The second entry has `FALSE` because it is the last entry for Sticky Hold in the array.

To really hammer home the concept, here is how the two Sticky Hold effects would work, written out in plain English:

*Only when the fish is within the fishing bar, the fish's movement speed value will be subtracted by 2.*  
*For this minigame, the size of the fishing bar will be increased by 8 (pixels).*

The list of possible values for `.happensWhen`, `.effectType`, and `.operand` can be found in the enums in the same file, below `sAbilityEffects`.  
The number used for `.effectAmount` **MUST** be a whole number (no decimals).  
Do not put new entries above the `{0},` at the very top of the array.  
The `FG_EFFECT_BAR_SIZE` and `FG_EFFECT_SCORE_START` effects can only be used with `FG_HAPPENS_ALWAYS`.  
An empty template has been included near the top of the array for your convenience.  
You can make custom effects for as many different abilities as you like. Get creative with it!

## Configs and Customization
Configs are defined in include/config/fishing_game.h. These are already documented in the file itself, so I won't list everything here. I'll just give a brief overview of some of the more noteworthy ones:
* `FG_MINIGAME_ON_SEPARATE_SCREEN`: This can set the minigame to be played on a separate screen instead of in the overworld. The game does this automatically (regardless of the config) if the minigame assets could not be loaded in the overworld due to sprite/palette limits.
* `FG_DO_DOTS_GAME_BEFORE_MAIN_GAME`: This determines whether to do the vanilla fishing minigame before the new minigame.
* `FG_PREVENT_FAILURE_IN_DOTS_GAME`: This determines whether the player is allowed to fail the vanilla minigame before the new minigame.
* `FG_VAGUE_FISH_FOR_OBSCURED`: If this is set to `TRUE` or if the Pokémon icon could not be properly loaded, the icon will be the vague fish sprite:  
![](https://github.com/Bivurnum/decomps-resources/blob/main/assets/gifs/fishing_minigame/vague_fish.gif)
* `FG_FLAG_FIRST_TIME_TUTORIAL`: Replace the `0` with a flag in order to display a description of how the game works the first time it starts.

Easily changed constants can be found at the top of the include/fishing_game.h file. I mentioned some of them in the section on random treasures, but there are constants for every aspect of the minigame. You can change how fast the score increases or decreases, change the size of the fishing bar for each rod type, change the width of the fish/treasure hitboxes, and more! Each constant is documented with comments in the file itself.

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