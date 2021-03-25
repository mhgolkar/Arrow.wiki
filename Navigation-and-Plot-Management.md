
Plot Management is the process of dividing your story/play to smaller scenes and/or sub-plots.
The way you do it, depends on your storytelling style and narrative preferences.

Navigation is another concept you may care about.
It's the way you pass your players (the audience) through different plots and sub-plots,
so they can enjoy interactive experience of your play/narrative.


## Scenes and Jumps

Arrow offers many handy tools for Navigation and Plot Management.
Scenes and the graph-node system is the basic ones.

Each scene can include one or many plots and/or sub-plots, consisted of nodes linked to one another.

You can link nodes by graph connections or by `Jump` nodes.

`Jump` nodes can navigate players to any (destination) node, either in the same scene or any other one.
They do not have any out going connection; instead, they give another node's name as target parameter,
and when played, continue the plot from that target node.

When there is no target node, play finishes right at the point.

> You can rename target nodes without any problem, jump nodes use internal UIDs to track the target
> and adapt themselves automatically to the new name.

Generally, we recommend to keep scenes independent and small as possible.
You may also have a main scene, serving as an overall map or an interactive table of contents.
This is a good practice and makes development of huge projects easier.


# Branching & Refolding

Branching and Refolding are the core elements you need to create a truly interactive experience.

By branching a plot-line you give your user different paths to explore.
When a decision can change the story or the ending.

Main Arrow tools useful to branch your story are `Interaction`, `Dialog` and `Randomizer` node-types.

Interaction and Dialog nodes accept one incoming connection (or via jump) and let user choose from a set of options.
Each of these options can navigate user to another node, so another possible plot-line.

Randomizer do exactly what they are supposed to do. They get one incoming connection
and send player to a randomly selected node, from a defined list of nodes (outgoing connections.)

Arrow provides more ways to introduce interactivity to your narrative via logic;
i.e. no-code programming, or combining variable-manipulator nodes with conditionals.
To learn more, check out [Variables and Logic](./variables-and-logic).

Refolding or merging is the opposite of branching.
It's when you navigate players, so they end up in a deterministic focal node.
Technical purpose of refolding is to limit or manage number of sub-plots by reducing possibilities.
In other words when you want some of independently growing sequences of story events, begun by different decisions,
to merge in a special event, so you can continue the rest of story with manageable number of branches.

Both `Hub` and `Jump` node-types can be used to refold your plots.
Hubs do merge via graphs on the same scene and Jumps are good when you want to merge from or to different scene(s.)


## Continuum Safety

Continuum Safety is a core ruling element of Arrow.
You don't need to actively care about it because it's all automatic.

Consider you have a focal node which is used as the target node for a few jumps from different scenes.
One may remove that node accidentally,
or due to a project being so big, one may think that it is just a normal modification.
Such a change will break the sequence of events and damage continuity of the narrative.

Under the hood, Arrow tracks most of the visible and invisible relations between resources.
Arrow knows that you have such jumps, so it prevents you from removing that *used or referred* node,
unless you remove or change all the other *user or dependent* nodes first.

This is called Continuum Safety.

You may experience it when the UI doesn't let you delete some nodes, macros, variables or characters.
You can check which nodes are depended on any resource
by looking for `Referrers` and/or `locate` button(s) in the respective tab of the inspector.

> If there is no dependent node, the `Referrers` will not show up.

> CAUTION!
>
> At the time Arrow doesn't care about exposed variables in content-oriented nodes.
> It means if you use `{variable}` parsing, you're responsible for part of your continuum safety.
>
> Albeit the feature is planned.

