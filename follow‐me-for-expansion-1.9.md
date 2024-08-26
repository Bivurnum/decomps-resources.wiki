I have updated [ghoulslash’s follow-me feature branch](https://github.com/ghoulslash/pokeemerald/tree/follow_me) to be compatible with version 1.9 of pokeemerald-expansion. Most of ghoulslash’s original code remains intact, so most of the credit still goes to them. I have, however, included some of my own quality of life features with this updated version. My changes are outlined further down this page.

To merge the branch into your project, enter these two commands into the console:  
`git remote add Bivurnum https://github.com/Bivurnum/pokeemerald`  
`git pull Bivurnum follow-me-expansion`

Or if you want to apply the changes manually, you can find the comparison here:  
[https://github.com/rh-hideout/pokeemerald-expansion/compare/master...Bivurnum:pokeemerald:follow-me-expansion](https://github.com/rh-hideout/pokeemerald-expansion/compare/master...Bivurnum:pokeemerald:follow-me-expansion)

## How to Use
### Set the Follower
The `setfollower` macro will turn the specified object into a follower. It requires the object id, the [follower flags](#follower_flags), and optionally the name of a custom script you want to run when the player interacts with the follower. If you do not include a script name (or you set it to `0`), the follower will default to their normal interaction script. If there is a follower Pokémon present, it will be returned to its Pokeball until the follow-me follower is destroyed.

Here's an example:  
`setfollower 3, FOLLOWER_ALL, MyScript_Eventscript_CustomFollowerScript`  
This would turn object number 3 on the current map into a follower, give them access to all following behaviors, and run a custom script when the player interacts with them.

### Follower Flags
These are required to tell the game what behavior you want the follower to have. They are defined in [include/constants/follow_me.h](https://github.com/Bivurnum/pokeemerald/blob/follow-me-expansion/include/constants/follow_me.h). The second list of flags is the same as the first, but with shortened names to make them easier to type when scripting. The first 8 flags in the list are individual behaviors, whereas the remaining three are bundles of flags.

For example, if you use `CAN_SURF` in `setfollower`, the follower will be able to Surf behind the player. If you use `ALL_WATER` instead, the follower will be able to Dive and go up Waterfalls in addition to being able to Surf. Keep in mind that `RUNNING_FRAMES` should only be used with objects that have a unique running animation (like the rivals) or else they won't be animated correctly. Feel free to add and use your own custom bundles of flags as needed.

### Follower Movements
You can use the `applymovement` macro on a follower by using `OBJ_EVENT_ID_FOLLOWER` for the object id. This is convenient for making the follower walk off-screen before destroying them. If a follower is not immediately next to the player while the controls aren't locked, the follower will try to take steps to get back into position as the player moves, sometimes walking through impassable areas (like through the middle of buildings).

You can also use `facefollower` to make both the player and the follower face each other.

To make sure the follower uses the correct animation frames, you should add an entry to `gFollowerAlternateSprites` in [src/follow_me.c](https://github.com/Bivurnum/pokeemerald/blob/follow-me-expansion/src/follow_me.c#L73). Only do this if your object has distinct animation frames for different behaviors (running, biking, surfing, etc). Follow the template for May that already exists there.

### Check for Follower
You can use the `checkfollower` macro to check whether or not a follow-me follower currently exists. It will set `VAR_RESULT` to `TRUE` if a follower exists, otherwise it will be set to `FALSE`.

### Destroy the Follower
The `destroyfollower` macro acts similarly to `removeobject`. It removes the follower object instantly and sets their flag (if they have one). If you have Pokémon followers enabled, the Pokémon will reappear the next time the player takes a step.

### Doorway Facing
By default, the player will turn to face the follower whenever they exit a doorway. In [include/constants/follow_me.h](https://github.com/Bivurnum/pokeemerald/blob/follow-me-expansion/include/constants/follow_me.h), you can toggle `FACE_FOLLOWER_ON_DOOR_EXIT` to FALSE if you want to disable that behavior.