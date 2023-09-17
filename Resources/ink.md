# Ink

[Ink](https://github.com/inkle/ink/tree/master) is a tool for writing complex choice-based branching stories. 

[Inky](https://github.com/inkle/inky) is a program for editing, building, and compiling Ink files.

The [Ink Unity Integration](https://assetstore.unity.com/packages/tools/integration/ink-unity-integration-60055) is a Unity plugin that exposes an API for working with story content in Unity.

## Install

For unity developers, we will need:
- ~~[Ink Unity Integration (plugin page)](https://assetstore.unity.com/packages/tools/integration/ink-unity-integration-60055)~~
- Apparently the one on the unity page is old as fuck, so [download it from github](https://github.com/inkle/ink-unity-integration/releases)
- [Inky for editing and compiling Ink files](https://github.com/inkle/inky/releases)


## Documentation

- [Writing with Ink](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md) is a tutorial that explains all the functionality in Ink's text editor.
- [Getting started with the runtime API](https://github.com/inkle/ink/blob/master/Documentation/RunningYourInk.md#getting-started-with-the-runtime-api) is the first page on the Ink Unity Integration about.

## Getting Started

Open the file `\gem\Assets\Story\global_variables.ink` in the Inky Editor. From there, you can see and edit all the included sub-files.

Follow the instructions on the Git-Lesson page for how to pull -> branch -> commit -> push.

## Formatting

The **narration** is in 2nd-person present tense. The reader is the gem, "you". The narrative tone should be silly for the most part, but serious in necessary moments. Narration should always use the `#portrait:none` tag.

### Pronouns
- The Gem (it/its)
- The Adventurer (they/them)
- The Alchemist (she/her)

### Punctuation
- `"Spoken words should be in double quotes!"`

    These double quotes are to be "simple quotes". As we are going to be editing in the Inky editor, Unicode “smart quotes” (`U+201C` and `U+201D`) are not easy to enter. Star also doesnt like them. Applications like MS Word and GDocs will auto-correct your quotes to smart quotes unless you turn it off. 

    If characters are quoting words, use single quote marks. Example: 
    
    `"They said 'no'."`

- `(Thought is conveyed in parentheses.)` Note that we only write in the Gem’s perspective, these should be in first person addressing the gem

- Emphasis can be done with *italics*. Format like html, with `<i>words</i>` For some reason, the `<b>bold</b>` tag doesn't work in our font.

- use backslash `\` to 'escape' special symbols (e.g. *, [], () etc), so they are recognized as punctuations instead of coding syntax. For example:

    `Whats going on? \(I'm not sure\)`

- use `~` for variable changes, e.g. `~has_dagger = false`

- Em-dashes -- styled as two hyphens, joined to the preceding word followed by a space, e.g. `Hello-- goodbye.` If the sentence ends with an em-dash, do not include a space, e.g. `Hello--`. If the sentence starts with an em-dash, do not include a space before the proceeding word, e.g. `--Okay!`

- Check out `{stopping}` and `{cycle}` in the full ink documentation for different ways of handling multiple options on a knot.

- Ellipses should be three separate periods, with no spaces between them. The Unicode Ellipsis character `U+2026` should be avoided. Example: `...`


### Tags

**Portraits** are called on the same line of text. The format is: 

`You have been dormant for so long. #portrait:none `

There are several portraits you can call from the tags. These are also the filenames of the sprites, so you can refer to those images in the art folder.

```
none
adv_annoyed
adv_annoyed_nogem
adv_confused
adv_confused_nogem
adv_curious
adv_curious_nogem
adv_frown
adv_frown_nogem
adv_happy
adv_happy_nogem
adv_neutral
adv_neutral_nogem
adv_smile
adv_smile_nogem
adv_worried
adv_worried_nogem
gem_angry
gem_excited
gem_free_angry
gem_free_excited
gem_free_neutral
gem_free_worried
gem_neutral
gem_statue_angry
gem_statue_excited
gem_statue_neutral
gem_statue_worried
gem_worried
```

**Text Speed Modifiers** Can also be called the same way.

`You are so. Goddamn. Bored. #speed:0.05`

You can use any number. 0.015 is the default. 0.001 is very fast. 0.06 is maybe the slowest you would want to go. This is the number of seconds to pause between showing a character.


## Notes

### File Organization

The ink directory is structured like this. There is one ink file for each scene.

```
C:.
│   global_variables.ink
│
└───sections
    ├───1_office.ink
    ├───2_spooky_hallway.ink
    ├───3_tut_puzzle_room.ink
    ├───4_south_hall.ink
    ├───5_spooky_lab.ink
    ├───6_south_puzzle_room.ink
    ├───7_library.ink
    ├───8_west_hall.ink
    ├───9_bedroom.ink
    ├───10_bathroom.ink
    ├───11_west_puzzle_room.ink
    ├───12_east_hall.ink
    ├───13_dining_hall.ink
    ├───14_kitchen.ink
    ├───15_cellar.ink
    ├───16_east_puzzle_room.ink
    ├───17_getting_outta_here.ink
    └───18_getting_outta_here.ink
```

The `global_variables.ink` file contains all top-level game variables. This centralizes things the developer needs to know about. This also provides a convenient place for writers to look for variables they could use to make their sections interesting and varied.

Remember, this should include game-like variables. Story options could be health gated, so Ink needs to know about health! Unity will keep Ink's values up to date as a response to game interactions.

This also includes the defined functions. These functiosn you can call from your story to trigger behaviors in Unity.

In the `sections` folder, we can have a file for each 'area' in the game. This allows us to place environment interactables as each Story Knot. 

### Story Flow

When using Ink with Unity, we will NOT be following the traditional story flow that Ink teaches. **Unity will start at a specific story knot by name upon interacting with an object in-game.** 
- This removes the need to link between knots
- This relies on the user to physically move their character to the next knot they want to interact with.

A Story Knot (surrounded by `===`) should be a single conversation. This corresponds to one user in-game interaction, for example:
- going up to an object and hitting interact
- defeating a certain enemy
- reaching a certain location in an area
- taking a certain amount of damage
- etc.

Using Stitches (using just `=`) is still open for the writers. Unity can access them, but the writers still need to do complex branching and need un-reserved tools. **If you start branching deeper than 3 levels in a single knot, start using stitches.**

Because all Knots are top-level (accessible anywhere) we need a way to limit what knots the game knows to load when considering an area. To accomplish this, all Knots should be named using this pattern:

```
=== {scene number}_{KnotName} ===
```

The scene number is the prefix number on the .ink file. Knots should use TitleCase, and a single underscore is the separator. This allows writers to use shorter names within a file, because they don't have to worry about global collisions.

Without Ink standalone knowing about how to go between Knots, testing your story is not straightforward. Create a `test.ink` file on your computer. From here, import 

### Object Existence

`[in progress]`

Using Unity allows us two ways to limit story choices:
1. Use variables in Ink to change what options are availible when an object is interacted with, AND
2. Use Unity to control the existence of interactable objects.

I am inclined to use Ink to keep track of what objects do as you interact with them, because this is more clear. If an object only exists sometimes, there should be an Ink variable in that Knot with a `__exists` (double underscore) for existence. This existence must be changed at a different part of the story when appropriate.



