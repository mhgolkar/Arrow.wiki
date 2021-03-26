or the list of *How-tos*


## Auto-playing Dialogs

> **Where a character just says something and you continue**

The `playable` checkbox for dialog node-type,
which is right under the list of dialog lines in the `Node` tab of the `Inspector` panel,
and is *on by default*, makes a dialog interactive,
so players need to choose and play a dialog line to continue even if there is only one line 
(this is default to give players more time to read the line.)

When you want to have a dialog *auto-played* just **toggle the Playable checkbox off**.

Any dialog for any character can be auto-playing. It's specially useful for NPCs.

When auto-playing a dialog node ...

+ if there is only one line of dialog, it'll be printed
+ if there are more than one lines of dialog, one of them will be played randomly,

... and you continue to the next node.

### Dialog Nodes are Partial

It's worth mentioning that `Dialog` nodes in Arrow are partial.
In other words, each dialog node conveys one side of a conversation.
Yes the name might be a little misrepresenting at the first sight.

This design choice together with playability option, make Arrow much more flexible.

Imagine when you want a play in which any of (2 or more) players can play one of the characters,
and you want all the sides to be able to choose all the lines, even the first one.
In such scenarios you will need partial dialog nodes.

> **... to have a character say something and give answer choices to a player, so how do I do this with Arrow ?**

It's really easy, just **chain the dialogs** and optionally make the first part auto-playing as instructed above.


## Interaction vs Dialog

> **What's the use for the `Interaction` node? Isn't it functionally identical to the `Dialog` one?**

Interaction is not identical to dialog.
Besides being independent of characters and having different data structure,
interactions are *semantically different* and serve another purpose.

Imagine the player/hero entering to a cabin in the woods.
You describe the scene via a content node:

"... dark and moist is the cabin ... On the old wooden table are a gun still smoking, a lantern and an oily bag."

Now you want to give the player these options:

+ Pick the lantern
+ Pick & load the gun
+ Inspect the bag

These are not parts of any conversation. Nothing is said.
Here you may use an instance of `Interaction`.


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


## Styling Contents

`Content` node-type supports minimal styling thanks to Godot support for `BBCode`.
Though it's limited at the time and the final results may depend on the runtime you use.
In other words you may get some BBCode blocks working only in the runtime (export.)

`CSS` styling is another method with a lot of advance possibilities. For more information, check out
the official [HTML-JS runtime](https://github.com/mhgolkar/Arrow/tree/main/runtimes/html-js).

