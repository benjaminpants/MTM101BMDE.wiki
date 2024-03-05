# Introduction
You may have a lot of assets in your mod, character sprites, posters, prefabs... You might've noticed it's started to pile up a little bit, and getting hard to keep track of what variable stores the specific thing you are looking for. You could go with a Dictionary<string, object>, but then you have to continually type cast.

The API provides a helper class, called AssetManager (located in [AssetManager.cs](https://github.com/benjaminpants/MTM101BMDE/blob/main/MTM101BMDE/AssetManager/AssetManager.cs)) that can assist with this annoying part of mod development.

# How To Use
Using AssetManager is quite easy. First, you need to add `using MTM101BaldAPI.AssetTools;` to the top of whatever class you want to put your AssetManager in. (I suggest only having one!)

In whatever class you decide to put it(I suggest the main class of your plugin), store it in an easily accessible variable, such as a static variable or a public variable of a singleton, setting it to `new AssetManager()`

You can then add objects to it via `AssetManager.Add<T>(string key, T value)` and get objects from it with `AssetManager.Get<T>(string key)`.

Replace AssetManager with the reference to your variable storing your mods AssetManager class.

Note that when adding an object of a type(Such as `Baldi`), the same object can also be retrieved with `AssetManager.Get<NPC>` as well as `AssetManager.Get<Baldi>`.

There are exceptions to the above, as AssetManager has a built in ignore list, excluding the following classes:
* object
* UnityEngine.Object
* UnityEngine.MonoBehavior
* UnityEngine.Behavior
* UnityEngine.ScriptableObject

# Functions
This section details the functions that exist in AssetManager in more depth to make asset storage easy.

## Get Values
### `T Get<T>(string key)`
Gets the object of the specified type with the specified key.
### `object this[Type type, string key]`
An indexer, used as `AssetManager[typeof(Type), "key"]`, returns the found object. The return value will require casting.
### `object this[string key]`
An indexer, used as ``AssetManager["key"]``, returns the found object. The return value will require casting.

**It is suggested to avoid using this indexer, as it can be incredibly slow.**
### `T[] GetAll<T>()`
Returns an array of every object of that type in the AssetManager.

## Add/Remove Values
### `void AssetManager.Add<T>(string key, T value)`
Adds the object to the AssetManager, including all its subtypes(except for those on the `ignorelist`)
### `void AddRange<T>(T[] range, Func<T, string> keyFunc)`
Adds a range of objects to the AssetManager, using the function to determine the key.
### `void AddFromResources<T>() where T : UnityEngine.Object`
Adds a range of objects to the AssetManager using `Resources.FindObjectsOfTypeAll<T>`.
### `void AddRange<T>(Dictionary<T, string> range, string prefix = "")`
Adds a range of objects to the AssetManager using a dictionary to determine the keys, with an optional prefix.
### `void AddRange<T>(T[] range, string[] keys)`
Adds a range of objects to the AssetManager using an array of objects and an array of keys.
### `bool Remove<T>(string key)`
Removes the value of the specified type from the AssetManager.

## Misc
### `int GetUniqueCount()`
Returns the count of unique entries in the AssetManager.
