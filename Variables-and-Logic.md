**Arrow as a game engine!**

Although Arrow is premised to be a narrative design tool for interactive storytelling.
It has tools which push it more towards being an engine for textual games (e.g. text adventures.)
Tools including variables, user input prompts, variable modifiers and conditional nodes,
help developers to introduce logic to their Arrow games, with no coding.
In this document, we review these tools.


## Variables

There are three kinds of variables in Arrow:
+ Numbers (num) which hold an integer.
+ Booleans (bool) which hold a binary state (i.e. `True` or `False.)
+ Strings (str) which hold text.

Variables in Arrow are global, so every scene, content and node can access to their value.

To create a variable switch to the respective tab in the `Inspector` panel.
You can create and modify initial value of any variable there,
but remember, to keep changes, you need to press the `set` button.
> You may need to use arrow buttons on the top-right corner of the panel to move the tab into view.


## Variable Modification

We can modify current value of any variable using variable modifier nodes:

+ `User_Input` nodes show a prompt message (question) to the user,
   and replace current value of their target variable with the input they get from the player.

+ `Variable_Update` nodes modify current value of their target variable.

    > Any variable type has its own set of operations and type-casting is not supported.
    
    > Some operations accept another variable as the right-hand side of the formula,
    > in that case if you select the same variable, the initial value of the variable will be used as rhs.
    
    > Arrow only recognize integers as number,
    > so during operations such as division, the fraction is always dropped in the result.

+ `Generator` nodes can create and set value for any variable in the runtime.

    > There are different methods for value generation, depending on the target variable's type.
    > Each of these methods has a set of options/rules that define how the value is created.
    > For example, an integer can be made randomly from a range and may be limited to odd or even numbers.


## Variable Parsing (Templating)

To expose a variable in content-oriented node-types including `Dialog`, `Interaction`, `Content`, etc.
place the variable name in curly brackets (e.g. `{HERO_NAME}`.)
When such nodes are being played,
the Arrow console and compatible runtimes will replace it with current value of the variable.

```
Hi {HERO_NAME}!
I'm RxD{ROBOT_CODE}; your robotic guide ...
```

will be translated to following,
if current value of `HERO_NAME` (str) is `Luke`
and `ROBOT_CODE` (num) is `7` :

```
Hi Luke!
I'm RxD7; your robotic guide ...
```

> You can use any name for your variables,
> though editor may modify it a little to make it exposure safe
> (i.e. removing curly brackets, and dots.)

> To make things smoother, since v1.2.0, if you rename a variable
> Arrow *will* change all the instance of the exposed variable for you automatically.


## Condition Nodes

`Condition` nodes compare current value of their target variable
to a specified value,
to current value of another variable
or to the initial value of the variable itself.

Condition nodes compare current state of their target variables using type-specific operators.
For example a number can be checked if it's lesser or equal to another number,
but type-casting is not supported so you can't compare numbers to strings or booleans
(e.g. `0` can't be compared with `false`.)


## Usage

Adding logic to your Arrow adventures, can advance them to higher levels of interactivity.
Yet you may not need them everywhere.

Recommended approach is to use Arrow's [navigation tools](./navigation-and-plot-management) to control
sequences of events, as much as possible. These tools are much easier to use and maintain.

Take advantage of logic when the story needs to control some values such as inventory, score, etc.
For example, you can define HP (health points) variables for your players and update them after each combat.
Then you may use `condition` nodes to see whether they are still alive (HP > 0)
or you need to `jump` to the afterlife scene to resurrect them.

> Bonus Tip!
> If you intend to check a variable many times in your story,
> create a `Macro` and reuse it as many times as you like via `Macro_Use` nodes.
> Macro_Use nodes play their target Macros which are reusable scenes.
> A Macro being played can jump to any other scene or finish without jump to continue the parent scene.

