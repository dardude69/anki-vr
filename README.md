# Anki VR

So I've got this really stupid idea for a holiday project.
This is so fucking dumb.

## Game Engine

Godot. Godot has recent VR plugins and stuff — easy.

## Interfacing With Anki

So there’s some open-source uhh “stuff” to communication with Anki. Rust has some good libraries, and I wonder if raw REST is an option too.

I need to learn a little bit about the Anki protocol, probably by looking at how other apps interface with it.

## Development Approach

1. VR scene
2. Programming “Interface” (Godot equivalent) to supported Anki functions — we will not bother supporting most Anki functions, just reviewing.
    1. Download decks
    2. Get next review
    3. Upload result
    4. Sync to online deck
3. Make that work in VR i.e. buttons and stuff
    1. Draw 3D text
    2. The buttons should float and be 3D, that would be cool
4. Hook it up to Anki
5. Publish it somewhere so people can laugh at it
