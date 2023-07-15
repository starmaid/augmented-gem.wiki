# Ink

[Ink](https://github.com/inkle/ink/tree/master) is a tool for writing complex choice-based branching stories. 

[Inky](https://github.com/inkle/inky) is a program for building and compiling Ink files.

The [Ink Unity Integration](https://assetstore.unity.com/packages/tools/integration/ink-unity-integration-60055) is a Unity plugin that exposes an API for working with story content in Unity.

## Install

For unity developers, we will need:
- ~~[Ink Unity Integration (plugin page)](https://assetstore.unity.com/packages/tools/integration/ink-unity-integration-60055)~~
- Apparently the one on the unity page is old as fuck, so [download it from github](https://github.com/inkle/ink-unity-integration/releases)
- [Inky for editing and compiling Ink files](https://github.com/inkle/inky/releases)


## Documentation

- [Writing with Ink](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md) is a tutorial that explains all the functionality in Ink's text editor.
- [Getting started with the runtime API](https://github.com/inkle/ink/blob/master/Documentation/RunningYourInk.md#getting-started-with-the-runtime-api) is the first page on the Ink Unity Integration about.

## Notes

### File Organization

The ink directory might be structured somewhat like this:

```
C:.
│   main.ink
│
├───locations
│       Floor0.ink
│       Floor1.ink
│       Floor2.ink
│
└───plot
        1_Entry.ink
        2_Mission.ink
        3_Exit.ink
```

The `main.ink` file contains all top-level game variables. This centralizes things the developer needs to know about. This also provides a convenient place for writers to look for how to make their sections interesting and varied.

Remember, this should include game-like variables. Story options could be health gated, so Ink needs to know about health! Unity will keep Ink's values up to date as a response to game interactions.

In the `locations` folder, we can have a file for each 'area' in the game. This allows us to place environment interactables as each Story Knot. 

In the `plot` folder, we can have certain story beats separated for ease of editing and tracking. The flow numerically should be roughly linear in time, with of course different options and branching plot jumping around. We might find it useful to create folders for un-reconcillable plot differences after large inflection points?

```
...
│
└───plot
    │   1_Entry.ink
    │   2_Mission.ink
    │   3_Exit.ink
    │
    ├───4_GotTooEvil
    │       4_BadEnding.ink
    │
    └───4_StayedGood
            4_GoodEnding.ink
```

But I don't know yet. That's just an idea.

### Story Flow

When using Ink with Unity, we will NOT be following the traditional story flow that Ink teaches. **Unity can start at a specific story knot by name upon interacting with an object in-game.** 
- This removes the need to link between knots
- This relies on the user to physically move their character to the next knot they want to interact with.

A Story Knot (surrounded by `===`) should be a single conversation. This corresponds to one user in-game interaction, for example:
- going up to an object and hitting interact
- defeating a certain enemy
- reaching a certain location in an area
- taking a certain amount of damage
- etc.

Using Stitches (using just `=`) is still open for the writers. Unity can access them, but the writers still need to do complex branching and need un-reserved tools.

Because all Knots are top-level (accessible anywhere) we need a way to limit what knots the game knows to load when considering an area. To accomplish this, all Knots should be named using this pattern:

```
=== {FileName}_{KnotName} ===
```

Files and Knots should use TitleCase, and a single underscore is the separator. This allows writers to use shorter names within a file, because they don't have to worry about global collisions.

Without Ink standalone knowing about how to go between Knots, testing your story is not straightforward. I don't know what a good solution to this is yet! Maybe we just have test.ink files in random locations that just import a few files?

### Object Existence

Using Unity allows us two ways to limit story choices:
1. Use variables in Ink to change what options are availible when an object is interacted with, AND
2. Use Unity to control the existence of interactable objects.

I am inclined to use Ink to keep track of what objects do as you interact with them, because this is more clear. If an object only exists sometimes, there should be an Ink variable in that Knot with a `__exists` (double underscore) for existence. This existence must be changed at a different part of the story when appropriate.

```
FILE: main.ink

// define an inventory
// (paren) indicates the item is in the list
// but we have to define every possible item in the inventory here.
LIST inventory = (sword), cool_rock, ancient_scroll

```

```
FILE: locations/RandomCave.ink

=== RandomCave_ChippedWall ===

You see a chipped section of wall.

{ true:
    // this is dumb logic to make it think its at the same level as the next questions, but still always appear.
    + walk away.
        you walk away.
        -> DONE
}
{ inventory ? sword:
    * Hit it with the pommel of your sword.
        You crack the pommel of your sword against the wall, which yields. A cool rock drops to the ground.
        ~ cool_rock_on_ground__exists = true
        -> DONE
- else:
    -> DONE
}


=== RandomCave_CoolRock ===

// Unity will be paying attention to these variables
// and will only spawn the item if this is true
VAR RandomCave_CoolRock__exists = false

You see a beautiful rock amidst rubble on the ground.

+ walk away.
    you walk away.
    -> DONE
* Pick up the rock.
    You inspect the rock, and add it to your bag.
    // we can de-spawn the rock after this as well.
    // we can add an item to an inventory.
    ~ cool_rock_on_ground__exists = false
    ~ inventory += cool_rock
    -> DONE

```

This saves you from having to gate the whole rock conversation around some conditional, that talks about "what rock?" because thats pointless.

