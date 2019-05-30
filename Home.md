# Phase 1 - Blocking

Let's start by blocking out the scenery in basic shapes. We'll use this to figure out how the park is going to be laid out (I reckon a few more pathways are called for) and how Jai's track modifications are going to affect the original scenery design.

![blocking meshes](https://i.imgur.com/koDw45K.png)

## Before you start

Open the github client and click ``Repository -> Pull``. Don't try working on old files, the reasoning for which should be obvious.

## Modelling in Blender

Clone the repo and open the .blend file in a recent version of the Blender 2.8 beta.

Collections are a new thing in Blender 2.8, and I've used them to organise the blend file. For example, enable or disable the *Legacy* collection to see the original Gaia models.

![outliner panel](https://i.imgur.com/MeT21LE.png)

The blocking meshes (for this phase) are all in the collection named *blocking*. Add all your meshes to this collection. If you accidentally add something to the wrong collection, press ``M`` to bring up the move dialog.

Use the provided dev textures in blender, which have names beginning with *Dev*. They will automatically have materials assigned when exported to NL2. To quickly UV unwrap the models, press ``U -> Cube Projection`` whilst in edit mode then set the *Cube Size* to 1.0 in the window that appears in the bottom-left of the screen.

![cube projected UV](https://i.imgur.com/nhl3bpa.png)

## Exporting

Select all of the objects in the blocking collection (right click the selection, and click ``Select Objects``) export as a Collada (DAE) file.

Use the default settings by pressing ``Operator Presets -> Default`` then export, overwriting the file ``~\Scenery\Dev\blocking.dae``

Open the park in NL2 and your meshes should be present and with their materials.

## GIT

Your github client should show the files you've changed. Add a note to say what you've added then click the ``commit`` button

![git commit](https://i.imgur.com/kAcHWYM.png)

Your commit hasn't been pushed to the server yet, so click either of the two ``push origin`` buttons to do that.

![git push](https://i.imgur.com/XkRkruY.png)

check back on the [github page](https://github.com/seasidememer/Gaia-Remastered) to confirm that worked, you should see your commit note against some of the folders/files.

## Your instructions suck

Ping me on discord if you need any help

