# Introduction
You might at some point, want to directly reference something from the base game, such as a prefab or specific Texture2D.

Although certain classes may be easily searchable through the [meta system](metadata), other types won't have, or currently don't have, a meta system.

In those use cases, you can use `Resources.FindObjectsOfTypeAll<T>()` to get an array of every resource of that type, then search by name or some other property to find what you are looking for. However, the difficulty is finding the right moment to call `Resources.FindObjectsOfTypeAll<T>()`, as all assets aren't loaded when the Awake function is called.

Of course, the API provides a useful system for this exact problem.

# The Register System
The API provides the following function for ensuring a moment in time where all of the game's assets are loaded in memory.

`LoadingEvents.RegisterOnAssetsLoaded(PluginInfo info, Action toRegister, bool post)`

Passing in an action (a void function) will cause it to be called when all assets are loaded into memory.

Set post to true if your mod does something that absolutely requires its register function to run last. This won't guarantee it'll run last, but it will guarantee it will run after all the non post functions.

Note that post runs after all the generation changes have been made! This shouldn't change much, just keep this in mind.

TODO: Write documentation on the other variants of LoadingEvents.RegisterOnAssetsLoaded

Post also is called after the API has applied all the [generator patches](Modifying-the-Generator).

# Preventing unloading/resetting of modified ScriptableObjects
If you have modified an already existing ScriptableObject, you might have noticed that after entering a game and exiting, it got reset! This can be solved by calling `.MarkAsNeverUnload()`, a function added by the API!

This prevents the ScriptableObject from unloading in memory and being reset.

If you experience any other random resetting of something you modified, try simply storing it in an AssetManager or field of some kind, as that is basically what `MarkAsNeverUnload` does.