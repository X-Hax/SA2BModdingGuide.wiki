# Funimation!

This table lists all the animations found in the .PRS archives in Sonic Adventure 2\resource\gd_PC.
Stage animations are found through splitting the game using Project Manager in SA Tools\tools. These are on a separate page so this page does not become clogged with information.

When the game data is split using SA Tools Hub, all of the extracted character animations will be placed in the `(Project Name)\figure\bin` folder path, labeled using their internal IDs within the MTN binaries. As many duplicate references exist within the files, only one file will be produced if there are multiple references to the same animation in a given binary. These references can be edited by opening the .ini file found within the given animation binary's folder and adjusting the information as necessary.

# Table of Contents
* [Common Animations](#common-animations)
* [Main Character Animations](#main-character-animations)
* [Multiplayer Character Animations](#multiplayer-character-animations)

# Common Animations <a name="introduction"></a>
Common animations are used universally for every character, apart from Eggman. Not all animations are used for all characters. Some animations are in other character PRS archives for their respective character.

These animations are stored in the `(Project Name)\figure\bin\plcommtn` folder path.

|ID|Description|Notes|
|-|-|-|
|0|Stand||
|1|Alternate stand|Used for standing still with a lightdash charge, and spawning into a stage
|2|Stand|Copy of 0, unused|
|3|Stand|Copy of 0, unused|
|4|Standing on an upwards slope||
|5|Standing on an downwards slope||
|6|Walking (Sonic, Metal Sonic)||
|7|Fast walk (Sonic, Knuckles, Metal Sonic)||
|8|Jogging (Sonic, Knuckles)||
|9|Running (Sonic, Knuckles)||
|10|Sprinting (Sonic)||
|11|Spinning|Spin Dash charge|
|12|Spinning|Copy of 11, Spin Dash/Light Attack|
|13|Springing||
|14|Spring to fall transition||
|15|Falling||
|16|Landing||
|17|Landing high||
|18|Braking||
|19|Begin pushing||
|20|Pushing||
|21|Hurt||
|22|Stand|Copy of 0, used as a transition from hurt animation|
|23|Floating||
|24|Wall slam||
|25|Wall slam recovery||
|26|Stand|Copy of 0, used for uncurling from a Spin Dash|
|27|Turning around after braking||
|28|Skidding on an upwards slope||
|29|Skidding on an downwards slope||
|30|Jumpball spin||
|31|Pick up object||
|32|Running with object||
|33|Braking with object||
|34|Turning around with object||
|35|Standing with object||
|36|Standing on upward slope with object||
|37|Standing on downward slope with object||
|38|Walking with object||
|39|Stand|Copy of 0|
|40|Pulling||
|41|Shaking tree|| 
|42|Shaking object|| 
|43|Grabbing tree||
|44|Holding tree||
|45|Springing with object||
|46|Midair transition with object||
|47|Falling with object||
|48|Landing with object||
|49|Throwing object|Used for targeting other objects|
|50|Throwing object|Copy of 49, non-targeting|
|51|Throwing object in midair|Used for targeting other objects|
|52|Throwing object in midair|Copy of 51, non-targeting|
|53|Put object down|Copy of 31| 
|54|Stage clear (Sonic)||
|55|Captured by ghost/slime||
|56|Breathe air bubble||
|57|Begin drowning||
|58|Drowning||
|59|Death by enemy||
|60|Stand|Copy of 0|
|61|Balancing on edge||
|62|Grabbing ledge||
|63|Climb up ledge||
|64|Flip up ledge||
|65|Jump||
|66|Jump spin||
|67|Begin falling from jump|Copy of 14|
|68|Falling from jump|Copy of 15|
|69|Begin failing to pick up a heavy object|only used for the test object SAMPLE L|
|70|Failing to pick up a heavy object|only used for the test object SAMPLE L|
|71|End failing to pick up a heavy object|only used for the test object SAMPLE L|
|72|Whistle||
|73|Throwing Chao into machine||
|74|Dash Ramp launch||
|75|Pulley hang||
|76|Rocket grab||
|77|Rocket hang||
|78|Pet Chao|
|79|Uproot|Unused|
|80|Scared||
|81|Recovery from being scared||
|82|Mystic Melody||
|83|Looking at Mystic Melody shrine|Used when the Mystic Melody Shrine has already been activated|
|84|Looking at Mystic Melody shrine|Copy of 83, used when examining the shrine without Mystic Melody|
|85|Sonic losing pose||

# Main Character Animations
* [Sonic](#sonic-the-hedgehog)
* [Shadow](#shadow-the-hedgehog)
* [Knuckles](#knuckles-the-echidna)
* [Rouge](#rouge-the-bat)
* [Mech Eggman](#mech-eggman)
* [Mech Tails](#mech-tails)
* [Tails](#tails)
* [Eggman](#dr-eggman)
* [Super Sonic](#super-sonic)
* [Super Shadow](#super-shadow)

## Sonic the Hedgehog <a name="introduction"></a>
Contains idles, lightdash, somersault, homing attacks, rails and trick animations.

These animations are stored in the `(Project Name)\figure\bin\sonicmtn` folder path.

| ID          | Description                                       
|--------------|------------------------------------------------------
| 87      |Lightdash            
| 88      |Idle 1
| 89      |Idle 2
| 90      |Somersault start
| 91      |Somersault start
| 92      |Somersault uncurl
| 93      |Somersault slide
| 94      |Somersault cancel
| 95      |Somersault jump back (no stick input and press jump when somersaulting)
| 96      |Somersault start
| 97      |Somersault to forward flip
| 98      |Somersault punch begin
| 99      |Somersault punch
| 100     |Homing lunge (unused?)
| 101     |Homing Attack Trick 1
| 102     |Homing Attack Trick 2
| 103     |Homing Attack Trick 3 (used for the somersault jump with stick input too)
| 104     |Grinding R (standing and leaning left)
| 105     |Grinding R (standing and leaning right)
| 106     |Grinding R (crouching and leaning left)
| 107     |Grinding R (crouching and leaning right)
| 108     |Grinding L (lean left)
| 109     |Grinding L (lean right)
| 110     |Grinding L (crouching, lean left)
| 111     |Grinding L (crouching, lean right)
| 112     |Losing balance Grind R (lean left)
| 113     |Losing balance Grind R (lean right)
| 114     |Grind trick (Awesome!))
| 115     |Grind trick (Cool!)
| 116     |Grind trick (Nice!)
| 117     |Ramp trick
| 118     |2P Special Attack
| 119     |2P Intro 2
| 120     |2P Intro 1

## Shadow the Hedgehog

These animations are stored in the `(Project Name)\figure\bin\teriosmtn` folder path.

## Knuckles the Echidna

These animations are stored in the `(Project Name)\figure\bin\knuckmtn` folder path.

## Rouge the Bat

These animations are stored in the `(Project Name)\figure\bin\rougemtn` folder path.

## Mech Eggman

These animations are stored in the `(Project Name)\figure\bin\ewalkmtn` folder path.

## Mech Tails

These animations are stored in the `(Project Name)\figure\bin\twalkmtn` folder path.

## Miles "Tails" Prower

These animations are stored in the `(Project Name)\figure\bin\milesmtn` folder path.

## Dr. Eggman

These animations are stored in the `(Project Name)\figure\bin\eggmtn` folder path.

## Super Sonic

These animations are stored in the `(Project Name)\figure\bin\ssonicmtn` folder path.

## Super Shadow

These animations are stored in the `(Project Name)\figure\bin\sshadowmtn` folder path.

# Multiplayer Character Animations

* [Amy](#amy-rose)
* [Metal Sonic](#metal-sonic)
* [Tikal](#tikal-the-echidna)
* [Chaos](#chaos-zero)
* [Chao Walker](#chao-walker)
* [Dark Chao Walker](#dark-chao-walker)

## Amy Rose

These animations are stored in the `(Project Name)\figure\bin\amymtn` folder path.

## Metal Sonic

These animations are stored in the `(Project Name)\figure\bin\metalsonicmtn` folder path.

## Tikal the Echidna

These animations are stored in the `(Project Name)\figure\bin\ticalmtn` folder path.

## Chaos Zero

These animations are stored in the `(Project Name)\figure\bin\chaos0mtn` folder path.

## Chao Walker

These animations are stored in the `(Project Name)\figure\bin\cwalkmtn` folder path.

## Dark Chao Walker

These animations are stored in the `(Project Name)\figure\bin\dwalkmtn` folder path.