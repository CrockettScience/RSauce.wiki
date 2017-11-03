# Making your First Game

## The Basic Overview
This guide will first walk you through the basics of RSauce, and then apply those basics to making a simple game.

### Introduction of the Entity Component System
RSauce uses a game design pattern known as an **Entity Component System**. An **Entity Component System** is an easy way to create complicated systems of entities without keeping track of complicated class "trees." Why is this so useful? Say you are designing an entity that represents a normal platform block, a-la Super Mario Brothers. You can walk on it, and if the player collides with it from underneath, it shatters, but you cannot pass through it from the sides; let's call this _behavior_. Most people who are familiar with Java and Object Oriented Programming will jump to making a `Class` for this, called `Block` which encapsulates this _behavior_. Let's say you also have enemies that perish if the player collides with them from above, but will kill the player if he collides from either side or underneath, also an example of _behavior_, and you make a class for that as well, called `Enemy`. This is straightforward enough, but what happens if you want to make an entity that seems like a block but is an enemy in disguise? You can't subclass both `Block` and `Enemy`, and each of those classes require common code that represents their respective _behavior_, so you cant make them interfaces.

The **Entity Component System** is the solution to these predicaments.

The **Entity Component System** defines `Entity` as a type that contains a Set of components, and can be acted upon by a `StepSystem` or a `DrawSystem`. These parts interplay in whats called the `Engine`, the Object at the heart of RSauce that keeps the entire thing moving.

`Engine` is a singleton class, to get the current instance of `Engine`:

    Engine engine = Engine.getEngine();

To add an `Entity` to the `Engine`:

    Entity ent = new Entity;
    engine.add(ent);

To give the `Entity` a sprite and position, use `DrawComponent`. `DrawComponent` is a `Component` built right into RSauce. Like other Components, `DrawComponent` implements the `Component` interface. It has a constructor:

    new DrawComponent(Graphic graphic, int x, int y, int z);

`graphic` represents the graphical asset (See the "Assets" section) that will be displayed at position `x` and `y` in the `Scene`. Let's use a `Sprite` for this. Let's call this already created `Sprite` `entSprite` for now:

    DrawComponent drawComp = new DrawComponent(entSprite, 100, 100, 0);
    ent.add(drawComp);

The last argument, `z` represents the depth at where the Entity will be drawn. Entities with `DrawComponent` with a greater `z` will be drawn on top, and vice versa. Like `DrawComponent`, you can create your very own components by implementing the `Component` interface. Components don't usually do anything by themselves however, They are meant to be acted on by a `System`, but to understand Systems, we first have to understand the game loop.

### The Game Loop
The **game loop** has 4 steps, "step", "pre-draw", "draw", and "post-draw", which are executed in that order. Most of the time, you'll only be concerned with two of those steps, "step" and "draw" (pre- and post- draw are just the steps that draw the background and foreground layers respectively, which will be discussed later in this guide). As such, there are two kinds of `System`, `StepSystem` and `DrawSystem`.

To create a `System`, you have to subclass one of those two systems (you cannot subclass `System` directly), either of which will give you three methods to implement: `addedToEngine()`, `removedFromEngine()`, and `Update()`. `addedToEngine()` and `removedFromEngine()` are called by the Engine when the `System` has been added or removed, and is useful for creating or disposing of resources. They will function identically whether it is a `StepSystem` or a `DrawSystem`. The function of `update()` will differ, however, and is the most important method you will implement in a `System`. A `StepSystem` will have it's `update()` method executed during the `step` step of the loop and `DrawSystem` will have it's `update()` method executed during the `draw` step of the loop. Most common game logic will go into a `StepSystem` while `DrawSystem`s will usually be reserved for operations where you want to draw on the screen, otherwise the `draw` steps will overwrite what's been drawn during the `step`.

So to summarize the **game loop**:

1. **STEP** - Executes all `StepSystem`s active in the engine.
2. **PREDRAW** - Draws all the backgrounds in the current `Scene`s `BackgroundAttribute`, if it has one.
3. **DRAW** - Executes all `DrawSystem`s active in the engine, including `RenderSystem`, which renders all entities with a `DrawComponent`.
4. **POSTDRAW** - Draws all the foregrounds in the current `Scene`s `BackgroundAttribute`, if it has one.