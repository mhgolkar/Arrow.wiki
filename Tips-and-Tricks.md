or the list of *How-tos*


## Auto-playing Dialogs
> **Where a character just says something and you continue**

The `playable` checkbox for dialog node-type,
which is right under the list of dialog lines in the `Node` tab of the `Inspector` panel,
and is *on by default*, makes a dialog interactive,
so players need to choose and play a dialog line to continue even if there is only one line 
(this is default to give players more time to read the line.)

When you want to have a dialog *auto-played* just **toggle the Playable checkbox off**.

Any character can have auto-playing dialogs. It's specially useful for NPCs.

When auto-playing a dialog node ...

+ if there is only one line of dialog, it'll be printed
+ if there are more than one lines of dialog, one of them will be played randomly,

... and you continue to the next node.


## Macro vs Scene
> **What is the difference between a scene and a macro? ... from a practical point of view**

Macros are reusable scenes.

You instantiate a macro and use it in other scene(s) via `Macro_Use` nodes
as many times as you like (somehow like functions.)

For example, when you want to check if the hero is still alive after every combat.
In that scenario you may make a macro which checks a variable (called `health_points`)
and if the variable is zero the macro jumps to a game-over scene,
otherwise it does nothing which means user will continue playing the normal plot-line.
Thanks to the macro, we don't need to recreate the nodes responsible for the health check, again and again.
We just update the variable and run the health-check macro.

