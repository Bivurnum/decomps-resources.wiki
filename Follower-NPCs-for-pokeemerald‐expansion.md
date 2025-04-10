![](https://i.imgur.com/TiFG6Zb.gif) ![](https://i.imgur.com/IhjXL3B.gif)

I have ported [ghoulslash’s follow-me feature branch](https://github.com/ghoulslash/pokeemerald/tree/follow_me) to be compatible with versions 1.9 and 1.10 of pokeemerald-expansion. Most of ghoulslash’s original code remains intact, so most of the credit still goes to them. I have, however, included some of my own quality of life features with this updated version.

To merge the branch into your project, enter these two commands into the console:  
`git remote add Biv-expansion https://github.com/Bivurnum/pokeemerald-expansion`  
`git pull Biv-expansion follower-npcs
`

Or if you want to apply the changes manually, you can find the comparison here:  
[https://github.com/rh-hideout/pokeemerald-expansion/compare/expansion/1.9.0...Bivurnum:pokeemerald-expansion:follower-npcs](https://github.com/rh-hideout/pokeemerald-expansion/compare/expansion/1.9.0...Bivurnum:pokeemerald-expansion:follower-npcs)

<details>
    <summary><i>Note for merging into expansion 1.10:</i></summary>

>   Any merge conflicts should be able to be resolved by accepting both changes (current first).  
>   Any files that have been deleted in 1.10 can remain deleted.
>
> After merging, you'll also want to toggle `SIDEWAYS_STAIRS_IMPLEMENTED` to TRUE in [include/config/overworld.h](https://github.com/Bivurnum/pokeemerald-expansion/blob/follow-me/include/config/overworld.h)
</details>

## How to Use
### Set the Follower
The `setfollowernpc` macro will turn the specified object into an NPC follower. It requires the object id, the [follower flags](#follower-flags), and optionally a custom script and a [battle partner](#battle-partner). If you do not include a custom script name (or you set it to `0`), the NPC follower will default to their normal interaction script. If there is a follower Pokémon present, it will be returned to its Pokeball until the NPC follower is destroyed.

Here's an example:  
`setfollowernpc 3, FNPC_ALL, MyScript_Eventscript_CustomFollowerScript, PARTNER_STEVEN`  
This would turn object number 3 on the current map into an NPC follower, give them access to all following behaviors, run that custom script when the player interacts with them, and adds the Steven battle partner to the follower ([more on this later](#battle-partner)).

The object ***MUST*** have an event flag or the NPC follower will not be created!

### Follower Flags
These are required to tell the game what behavior you want the NPC follower to have. They are defined in [include/constants/follower_npc.h](https://github.com/Bivurnum/pokeemerald-expansion/blob/follow-me/include/constants/follower_npc.h). The second list of flags is the same as the first, but with shortened names to make them easier to type when scripting. The first 7 flags in the list are individual behaviors, whereas the remaining three are bundles of flags. For example, if you use `FNPC_SURF` in `setfollowernpc`, the NPC follower will be able to Surf behind the player. If you use `FNPC_ALL_WATER` instead, the NPC follower will be able to Dive and go up Waterfalls in addition to being able to Surf. Feel free to add your own custom bundles of flags to the file to meet your needs.

Keep in mind that certain flags should only be used if the object has the unique animation frames associated with that flag. For example, if you use `FNPC_RUNNING`, but the object does not have frames specifically for a running animation, their movements will be very buggy whenever the player runs. However, if you do not use the `FNPC_RUNNING` flag, that same object will simply use their regular walking animation frames, just sped up.

To make sure the NPC follower uses the correct animation frames, you should add an entry to `gFollowerAlternateSprites` near the top of [src/follower_npc.c](https://github.com/Bivurnum/pokeemerald-expansion/blob/follow-me/src/follower_npc.c#L68). Only do this if your object has distinct animation frames for different behaviors (running, biking, surfing, etc). Follow the templates for May and Brendan that already exist there.

### Follower Movements
You can use the `applymovement` macro on an NPC follower by using `OBJ_EVENT_ID_NPC_FOLLOWER` for the object id. This is convenient for making the NPC follower walk off-screen before destroying them. If an NPC follower is not immediately next to the player while the controls aren't locked, it will try to take steps to get back into position as the player moves, sometimes walking through impassable areas (like through the middle of buildings).

You can also use `facefollowernpc` to make both the player and the NPC follower face each other.

### Check for Follower
You can use the `checkfollowernpc` macro to check whether or not an NPC follower currently exists. It will set `VAR_RESULT` to `TRUE` if an NPC follower exists, otherwise it will be set to `FALSE`.

### Hide the Follower
The `hidefollowernpc` macro makes the NPC follower walk into the player and be hidden. The game will wait until the movement is finished before continuing with the script. There is an optional parameter that can be used to set the desired walk speed for the movement. It can be from `0` (slowest) to `3` (fastest). If a walk speed is not specified, it will default to the normal walk speed. The NPC follower will reappear the next time the player takes a step (outside of scripts).

### Destroy the Follower
The `destroyfollowernpc` macro acts similarly to `removeobject`. It removes the NPC follower object instantly and sets their flag. If you have Pokémon followers enabled, the Pokémon will reappear the next time the player takes a step.

### Doorway Facing
By default, the player will turn to face the NPC follower whenever they exit a doorway. In [include/config/overworld.h](https://github.com/Bivurnum/pokeemerald-expansion/blob/follow-me/include/config/overworld.h), you can toggle `OW_FACE_NPC_FOLLOWER_ON_DOOR_EXIT` to FALSE if you want to disable that behavior.

## Battle Partner
If you assign a battle partner to the NPC follower, that partner will fight alongside the player in all trainer battles while the follower is present. This turns all battles into multi battles, whether against one opponent or two.

You can use any battle partner that has been defined in [include/constants/battle_partner.h](https://github.com/Bivurnum/pokeemerald-expansion/blob/follow-me/include/constants/battle_partner.h). The partners' information and Pokémon teams can be set in [src/data/battle_partners.party](https://github.com/Bivurnum/pokeemerald-expansion/blob/follow-me/src/data/battle_partners.party).

To change the battle partner of an existing NPC follower, you can use the `changefollowerbattler` macro with the desired partner ID. If you change the ID to `0`, the NPC follower will not participate in any battles until you change it back to a valid partner ID.

Keep in mind that only the first 3 Pokémon in the player's party will participate in multi battles. The other three party members are temporarily replaced with the partner's Pokémon. This means the last three Pokémon in the player's party will not receive any experience points (even from the EXP Share).

There are a few battle partner configs that you can toggle in [include/config/overworld.h](https://github.com/Bivurnum/pokeemerald-expansion/blob/follow-me/include/config/overworld.h):
* `OW_FLAG_HEAL_AFTER_FOLLOWER_BATTLE`: The player's party can be automatically healed after every partner battle. Set it to a flag to toggle it on/off with scripts, or set it to `ALWAYS` to have it happen every time.
* `OW_FLAG_PARTNER_WILD_BATTLES`: The battle partner can join the player for wild battles. Set it to a flag to toggle it on/off with scripts, or set it to `ALWAYS` to have it happen every time.
* `OW_NPC_FOLLOWER_WILD_BATTLE_VS_2`: Wild battles with a battle partner default to two wild Pokémon appearing. You can set this to `FALSE` to make only one wild Pokémon appear.
* `OW_NPC_FOLLOWER_PARTY_PREVIEW`: By default, a preview of the player's and partner's teams will be shown at the start of every trainer battle. Set this to `FALSE` to disable this feature. 