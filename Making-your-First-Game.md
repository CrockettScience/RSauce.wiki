# Making your First Game

## The Basic Overview

### Introduction of the Entity Component System
RSauce uses a game design pattern known as an **Entity Component System**. An **Entity Component System** is an easy way to create complicated systems of entities without keeping track of complicated class "trees." Why is this so useful? Say you are designing an entity that represents a normal platform block, a-la Super Mario Brothers. You can walk on it, and if the player collides with it from underneath, it shatters, but you cannot pass through it from the sides; let's call this _behavior_. Most people who are familiar with Java and Object Oriented Programming will jump to making a `Class` for this, called `Block` which encapsulates this _behavior_. Let's say you also have enemies that perish if the player collides with them from above, but will kill the player if he collides from either side or underneath, also an example of _behavior_, and you make a class for that as well, called `Enemy`. This is straightforward enough, but what happens if you want to make an entity that seems like a block but is an enemy in disguise? You can't subclass both `Block` and `Enemy`, and each of those classes require common code that represents their respective `behavior`, so you cant make them interfaces.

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

The last argument, `z` represents the depth at where the Entity will be drawn. Entities with `DrawComponent` with a greater `z` will be drawn on top, and vice versa.

### The Game Loop
Coming Soon...